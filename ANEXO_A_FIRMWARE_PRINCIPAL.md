# ANEXO A - CÓDIGO-FONTE DO FIRMWARE PRINCIPAL

Este anexo contém a listagem completa do código-fonte do firmware principal do sistema MARKOO.

---

## A.1 - Arquivo Principal (main.py)

**Localização:** `markoo_firmware/main.py`

```python
"""
Main application for handling commands and managing storage.

This application uses FastAPI to expose endpoints for handling various commands
and managing storage operations. It includes logging for requests and responses.
"""

from services.API_Services import API_Services
from fastapi import Request, FastAPI
import uvicorn
import logging
from utils.utils import STATUS
from dotenv import load_dotenv

assert load_dotenv()


# Logging system
logging.basicConfig(filename='/home/markoo/markoo_env/markoo_firmware/logs/app.log', level=logging.INFO, format='%(asctime)s - %(levelname)s - %(message)s')

# FastAPI application instance
app = FastAPI()

# Instance of the API_Services class
services = API_Services()


# Handlers for record commands
record_command_handlers = {
    "RECORD":services.handle_record_command,
    "RESUME":services.handle_resume_command,
    "PAUSE":services.handle_pause_command,
    "STOP":services.handle_stop_command,
    "SEND":services.handle_send_command,
}


"""
    Handle record-related commands.

    Args:
        request (Request): FastAPI Request object containing JSON payload.

    Returns:
        dict: Response object indicating success or failure.
"""

@app.post("/cmd")
async def cmd_handle(request: Request):
    json_data = await request.json()
    client_id = json_data.get("client_id")
    command = json_data.get("cmd")

    logging.info(f"Received command: {command} from client: {client_id}")

    handler = record_command_handlers.get(command)
    if handler != None:
        return handler(json_data)
    else:
        logging.warning(f"Unknown command: {command}")
        return {"status": "error", "message": "Invalid command"}


# Handlers for storage management commands

storage_command_handlers = {
    "LIST_ALL": services.list_all_dir,
    "LIST_SESSION": services.list_client_sessions,
    "LIST_ACTIVITYS": services.list_session_activitys,
    "FULL_CLEANUP": services.full_cleanup,
    "DELETE_SESSION":services.delete_client_session,
    "DELETE_ACTIVITY":services.delete_session_activity,
    "STORAGE_USAGE":services.get_disk_usage,
}


"""
    Handle storage management commands.

    Args:
        request (Request): FastAPI Request object containing JSON payload.

    Returns:
        dict: Response object indicating success or failure.
"""

@app.post("/storage_manager")
async def storage_manager(request: Request):
    json_data = await request.json()    
    command = json_data.get("cmd")  
    client = json_data.get("client_id")
    logging.info(f"Recived storage command: {command} from client: {client}")

    handler = storage_command_handlers.get(command)
    if handler != None:
        return handler(json_data)
    else:
        logging.warning(f"Unknown command: {command}")
        return {"status": "error", "message": "Invalid command"}


# Mapping of status values to their string representations

status_value = {
    STATUS.IDLE:"IDLE",
    STATUS.RECORDING:"RECORDING",
    STATUS.PAUSED:"PAUSED",
}


"""
    Get the current device status.

    Returns:
        str: String representation of the device's current status.
"""
@app.get("/status")
async def get_status():
    return status_value.get(services.get_device_status())



def main():
    uvicorn.run(app, host="markoo.local", port=8000)

if __name__ == '__main__':
    main()
```

---

## A.2 - Serviço de API (API_Services.py)

**Localização:** `markoo_firmware/services/API_Services.py`

```python
from services.RecordController import RecordController
from services.Storage import DataStorage
import threading
from utils.utils import *
from devices.Fan import FanControll
from devices.DHT_sensor import TempHumSensor
import json
import uuid
import os
from services.AWS_Sender import AWS_Sender



"""
    @class API_Services
    @brief Provides API services for controlling a hardware recording device.

    @details This class acts as the main API handler for a hardware device that has 
             a camera, microphones, and internet access. It listens for commands 
             and performs corresponding actions such as starting and stopping 
             recordings, managing storage, uploading files to AWS, and retrieving 
             system status.
"""

class API_Services():

    """
        @brief Initializes the API services.

        @details This method sets up controllers for managing recording, fan control, 
                 AWS services, storage, and environmental sensors. It also initializes 
                 locks to ensure thread-safe operations.
    """
    def __init__(self):
     
        self.controller = RecordController()
        self.fan_controll = FanControll("/dev/gpiochip0")
        self.lock = threading.Lock()
        self.aws_service_controll = AWS_Sender()
        self.storage = DataStorage()
        self._set_aws_configs()
        self.tempHumSensor = TempHumSensor(25)
        self.time_stamp_start = None
        self.time_stamp_end = None
        

    """
        @brief Handles the command to start a new recording.

        @param data Dictionary containing client session details.

        @return A command response indicating the recording status.

        @details This method performs the following actions:
                 - Turns off the cooling fan noise reduction.
                 - Configures storage directories.
                 - Starts a new video/audio recording session.
        """
    
    def handle_record_command(self, data: dict):
        with self.lock:

            self.fan_controll.turn_fan_off()
            if self._set_and_create_client_dir(data) == CODE.DISK_FULL_ERROR:
                return "Error to create/populate client directory: Disk full"
            self.controller._set_storage_config(data.get("client_id"),data.get("session"),data.get("activity"),self.storage.get_path_dir())
            self.time_stamp_start = get_current_time()
            record_ret = self.controller._record()

        if record_ret == CODE.CAPTURE_STARTED:
            return create_command_response(info="Capture started")
        elif record_ret == CODE.CAPTURE_START_FAIL:
            return "Error to start video/audio tasks: Check for camera and mics in the device"
        elif record_ret == CODE.DEVICE_RUNNING:
            return create_command_response(info="Device already running" )

    """
    @brief Resumes a paused recording session.

    @param data (Optional) Dictionary for future extensibility.

    @return A command response indicating the recording status.

    @details If the recording was paused, this method resumes it. 
             If the device is already recording, it returns a confirmation.
             If the device is idle, resuming is not possible.
    """

    def handle_resume_command(self,data: dict = None):
        with self.lock:
            resume_ret = self.controller._resume()
        if resume_ret == CODE.DEVICE_RUNNING:
            return create_command_response(info="Device running")
        elif resume_ret == CODE.DEVICE_IDLE:
            return create_command_response(info="Device in IDLE")
        elif resume_ret == CODE.DEVICE_RESUMED:
            return create_command_response(info="Device resumed")
    
    """
    @brief Pauses an active recording session.

    @param data (Optional) Dictionary for future extensibility.

    @return A command response confirming the pause action.

    @details This method pauses the recording if it is running.
             If the device is idle, there is nothing to pause.
    """

    def handle_pause_command(self,data: dict = None):
        with self.lock:
            pause_ret = self.controller._pause()
        if pause_ret == CODE.DEVICE_PAUSED:
            return create_command_response()
        elif pause_ret == CODE.DEVICE_IDLE:
            return create_command_response()

    """
        @brief Handles the command to stop the recording.

        @param data Dictionary containing client session details.

        @return A command response indicating that the recording has stopped.

        @details This method stops the recording process, saves metadata, and 
                 turns the cooling fan back on.
    """

    def handle_stop_command(self,data: dict):
        with self.lock:
            self.time_stamp_end = get_current_time()
            stop_ret = self.controller._stop()
            self.fan_controll.turn_fan_on()
        if stop_ret == CODE.DEVICE_STOPPED:
            print("Device already stopped")
            ret = create_command_response(info="Device already stopped") 
            return ret
        else:
            self._save_metadata(stop_ret,data)
            ret = create_command_response(info="Stopping Device and putting in IDLE")
            return ret
        
  
    def _set_status_file_info(self,status:str):
        status_info = {
            "status":status,
            "modified_at": get_current_time()
        }

        return status_info
    

    """
    @brief Saves recording metadata as a JSON file.

    @param metadata Dictionary containing video and audio metadata.
    @param client_id The client ID associated with the session.
    @param session The session identifier.
    @param activity The recorded activity.

    @details This method stores session details such as timestamps, environmental data 
             (temperature and humidity), and recording metadata. The data is saved 
             as a JSON file in the session directory.
    """

    def _save_metadata(self,metadata,data:dict):
        
        print("Enter function")

        client_dir = self.storage.get_path_dir()
        client_id = data.get("client_id")
        session = data.get("session")
        activity = data.get("activity")
        request_metadata = data.get("json_data")
    

        json_metadata = {
            "client_id": client_id,
            "device_id": uuid.getnode(),
            "session": session,
            "activity": activity,  
            "temperature": self.tempHumSensor.get_temp(),
            "humidity": self.tempHumSensor.get_humidity(),
            "timestamp_start": self.time_stamp_start,
            "timestamp_end": self.time_stamp_end,
            "video_metadata": metadata['Video'],
            "audio_metadata": metadata['Audio'],
            "request_metadata": request_metadata
        }    


        json_obj = json.dumps(json_metadata)
        
        

        with open(f"{client_dir}/{client_id}_{session}_{activity}.json","w") as json_file:
            json_file.write(json_obj)


    """
    @brief Retrieves the current device status.

    @return The current recording status of the device.

    @details This method queries the recording controller to determine whether 
             the device is idle, recording, or paused.
    """
    def get_device_status(self):
        return self.controller.get_status()
    

    """
    @brief Handles the command to upload session data to AWS.

    @param data Dictionary containing client session details.

    @details This method starts an asynchronous thread to zip the session data 
             and upload it to AWS S3 using a signed URL.
    """

    def handle_send_command(self,data: dict):
        threading.Thread(target=self.async_s3_send,args=(data.get("client_id"),data.get("session")),daemon=True).start() 

    """
    @brief Configures AWS authentication settings.

    @details This method retrieves AWS credentials and API details from environment 
             variables and applies them to the AWS service controller.
    """

    def _set_aws_configs(self):
        self.aws_service_controll.set_client_id(os.getenv("AWS_MARKOO_CLIENT_ID"))
        self.aws_service_controll.set_user_pool_id(os.getenv("AWS_MARKOO_USER_POOL_ID"))
        self.aws_service_controll.set_user_credentials(os.getenv("AWS_MARKOO_USER"),os.getenv("AWS_MARKOO_PASSWORD"))
        self.aws_service_controll.set_api_url(os.getenv("AWS_API_URL"))


    """
    @brief Asynchronously uploads session data to AWS S3.

    @param client_id The client ID associated with the session.
    @param session The session identifier.

    @return A message indicating success or failure.

    @details This method:
             - Compresses the session directory into a ZIP file.
             - Retrieves an authentication token.
             - Requests a signed URL.
             - Uploads the file to S3.
             - Deletes the ZIP file upon successful upload.
    """

    def async_s3_send(self,client_id,session):
        media_path = os.getenv("MEDIA_PATH")
        if check_session_dir(media_path=media_path,client_id=client_id,session=session):
            
            file_path = zip_directory(media_path,f"{client_id}_data_{session}",f"{client_id}_{session}.zip")
            self.aws_service_controll.get_cognito_token()
            self.aws_service_controll.set_signed_url(f"{self.controller.storage.get_client_dir()}.zip")
            if self.aws_service_controll.upload_to_s3(file_path):
                delete_zip_file(file_path)
                return "Session uploaded"
            else:
                return "Error to upload session, try again send with the same session again or check device network"
        else:
            return "Directory does not exists"
    

    """
    @brief Lists all session directories.

    @return A list of all client session directories stored on the device.
    """
    def list_all_dir(self,data_dic: dict):
        return self.storage.get_dir_list() 

    """
    @brief Lists all sessions for a specific client.

    @param data_dic Dictionary containing the client ID.

    @return A list of session names associated with the client.
    """
    def list_client_sessions(self, data_dic: dict):
        return self.storage.get_client_sessions(data_dic)

    """
    @brief Lists all recorded activities for a client session.

    @param data_dic Dictionary containing client session details.

    @return A list of recorded activity files within the session directory.
    """
    def list_session_activitys(self, data_dic: dict):
        return self.storage.get_client_session_activity_list(data_dic)

    
    """
    @brief Deletes all stored data from the device.

    @return A confirmation message indicating whether cleanup was successful.

    @details This method performs a full cleanup of the storage device, 
             removing all stored recordings and metadata. If the device is 
             currently recording, cleanup is not allowed.
    """
    def full_cleanup(self, data_dic: dict = None):
        if self.get_device_status() != STATUS.IDLE:
            return "DEVICE RUNNING CANT DELETE NOW"
        else:
            self.storage.full_clean_up()
            return "FULL CLEANUP"
    
    
    """
    @brief Deletes an entire client session directory.

    @param data_dic Dictionary containing client session details.

    @return A message indicating success or failure.

    @details If the device is idle, this method removes the session directory from storage.
    """
    def delete_client_session(self ,data_dic: dict):
        if self.get_device_status() != STATUS.IDLE:
            return "DEVICE RUNNING CANT DELETE NOW"
        else:
            if self.storage.remove_dir(data_dic):
                return "CLIENT SESSION DELETED"
            else:
                return "ERROR TO DELETE CLIENT SESSION"

    
    
    """
    @brief Deletes a specific recorded activity from a client session.

    @param data_dic Dictionary containing client session details.

    @return A message indicating success or failure.

    @details Removes an individual activity file if the device is idle.
    """
    def delete_session_activity(self, data_dic: dict):
        if self.get_device_status() != STATUS.IDLE:
            return "DEVICE RUNNING CANT DELETE NOW"
        else:
            if(self.storage.remove_activity_file(data_dic)):
                return "CLIENT SESSION ACTIVITY DELETED"
            else:
                return "ERROR TO DELETE CLIENT SESSION ACTIVITY (CHECK IF FILE EXISTS WITH LISTS COMMANDS)"


    
    """
    @brief Retrieves disk space usage.

    @return A dictionary containing total and used disk space in GiB.

    @details This method provides an overview of the available storage. 
             If the device is currently recording, storage usage cannot be retrieved.
    """
    def get_disk_usage(self,data_dic: dict):
        if self.get_device_status() != STATUS.IDLE:
            return "DEVICE RUNNING CANT CHECK NOW"
        else:
            usage_info = self.storage.get_storage_usage()
            total = usage_info.get("TOTAL")
            used = usage_info.get("USED")
            usage = {
                "TOTAL":f"{total} GiB - 100%",
                "USED":f"{used} GiB - {round(((used*100)/total),2)}%",
            }
            return usage
        

    """
    @brief Creates a directory for storing session data.

    @param data Dictionary containing client session details.

    @return A status code indicating success or failure.

    @details This method checks if sufficient disk space is available before 
             creating a new session directory. If disk usage exceeds 98%, 
             the operation is blocked.
    """
    def _set_and_create_client_dir(self,data: dict):
        usage = self.storage.get_storage_usage()
        user_percent = round((usage.get("USED") * 100)/usage.get("TOTAL"),2)
        if user_percent > 98.00:
            return CODE.DISK_FULL_ERROR
        else:
            self.storage.set_client_dir(data.get("client_id"),data.get("session"))
            self.storage.create_client_dir()
```

---

## A.3 - Controlador de Gravação (RecordController.py)

**Localização:** `markoo_firmware/services/RecordController.py`

```python
from utils.utils import *
import threading
from services.LedsSignal import LedSignal
import subprocess
import re
import logging
from devices.Audio import Recorder
from devices.Video import VideoCap
import time
import errno, sys


"""
    @class RecordController
    @brief Manages the recording process for video and audio.

    @details This class is responsible for handling video and audio recording, 
    managing LED status indicators, and handling errors related to camera and microphone access.
"""

class RecordController():

    """
        @brief Initializes the recording controller.

        @details This method initializes the LED signals, logging configurations, 
        and video/audio recording resources. It also handles errors related to opening 
        the camera and microphone, setting appropriate error states and LED signals.
    """
    def __init__(self) -> None:
        self.leds = LedSignal("/dev/gpiochip0")
        self.path_log: str = "app.log"
        self.audio_file_name: str = None
        self.video_file_name: str = None
        self.dir_path: str = None

        logging.getLogger(self.path_log)
        try:
            self.video = VideoCap()
            self.video.open_recording_resources()
        except CameraOpen as error:
            print(f"Error to open camera riserd: {error}")
            logging.error(f"Error to open camera riserd: {error}")
            self.leds.set_error_event()
            threading.Thread(target=self.leds.camera_open_patter,args=(),daemon=True).start()
            time.sleep(10)
            self.leds.clear_error_event()
            sys.exit(errno.EACCES)
            
        except VideoFrameCapture as error:
            print(f"Error to capture frame from camera riserd: {error}")
            logging.error(f"Error to capture frame from camera riserd: {error}")
            self.leds.set_error_event()
            threading.Thread(target=self.leds.camera_capture_patter,args=(),daemon=True).start()
            time.sleep(10)
            self.leds.clear_error_event()
            sys.exit(errno.EACCES)

        try:
            self.audio = Recorder()
            self.audio.open_recording_resources()
        except MicrophoneOpen as error:
            print(f"Error to open microphone riserd: {error}")
            logging.error(f"Error to open microphone riserd: {error}")
            self.leds.set_error_event()
            threading.Thread(target=self.leds.microphone_open_patter,args=(),daemon=True).start()
            time.sleep(10)
            self.leds.clear_error_event()
            sys.exit(errno.EACCES)
        except AudioFrameCapture as error:
            print(f"Error to capture frame from microphone riserd: {error}")
            logging.error(f"Error to capture frame from microphone riserd: {error}")
            self.leds.set_error_event()
            threading.Thread(target=self.leds.microphone_capture_patter,args=(),daemon=True).start()
            time.sleep(10)
            self.leds.clear_error_event()
            sys.exit(errno.EACCES)

        self.status = STATUS.IDLE
        self.leds.set_app_start_service()


    """
        @brief Sets the file storage configuration.

        @param client_id The client identifier.
        @param session The session identifier.
        @param activity The activity identifier.
        @param path The directory path where the files will be stored.

        @details This method formats file names based on client, session, and activity 
        and stores them in the appropriate directory path.
    """
    def _set_storage_config(self, client_id : str,session : str,activity : str, path: str):
        file_name_structure = f"{client_id}_{session}_{activity}"
        self.video_file_name = f"{file_name_structure}.mp4"
        self.audio_file_name = f"{file_name_structure}.wav"
        self.dir_path = path

    """
        @brief Starts the recording process.

        @return A CODE enum indicating the recording status.

        @details This method starts video and audio recording if the status is IDLE.
        It updates the LED signals accordingly.
    """
    def _record(self) -> CODE:
        if self.status == STATUS.IDLE:            
            try:
                logging.info("Starting daemon tasks (record, write)")
                print("Starting Video record")
                self.video.start(self.video_file_name,self.dir_path)
                print("Starting audio record")
                self.audio.start(self.audio_file_name,self.dir_path)
                
                self.leds._clear_events()
                self.leds.recording_pattern()
                self.status = STATUS.RECORDING
                return CODE.CAPTURE_STARTED
            except Exception as error:
                logging.exception(f"An exception occurred while try to start daemon tasks: {error}")
                print("An exception occurred while try to start daemon tasks: ",error)
                return CODE.CAPTURE_START_FAIL
    
        elif self.status == STATUS.RECORDING:
            print("recording already running")
            return CODE.DEVICE_RUNNING
        elif self.status == STATUS.PAUSED:
            print("Cant record with device paused try resume or stop then record")
            return CODE.DEVICE_PAUSED
        else:
            print("Something goin wrong that should not be able to reach here")
            sys.exit(errno.EACCES)

    """
        @brief Pauses the recording process.

        @return A CODE enum indicating the pause status.

        @details This method pauses both video and audio recording and sets 
        the appropriate LED pattern.
    """
    def _pause(self):
        if self.status == STATUS.PAUSED:
            logging.warning("Device already paused")
            print("Device already paused")
            return CODE.DEVICE_PAUSED
        elif self.status == STATUS.IDLE: 
            logging.warning("Device in IDLE")
            print("Device in IDLE")
            return CODE.DEVICE_IDLE
        elif self.status == STATUS.RECORDING:
            self.video._pause_record_video()
            self.audio._pause_record_audio()
            logging.info("Device Paused")
            self.status = STATUS.PAUSED
            # move this to inside ledsignal class
            self.leds.set_status_event()
            threading.Thread(target=self.leds.recording_pause_pattern,args=(),daemon=True).start()
            # move this to inside ledsignal class
            return CODE.DEVICE_PAUSED
        else:
            print("Something goin wrong that should not be able to reach here")
            sys.exit(errno.EACCES)

    """
        @brief Resumes a paused recording.

        @return A CODE enum indicating the resume status.

        @details If the recording is paused, it resumes video and audio capture
        and updates the LED signals.
    """
    def _resume(self):
        if self.status == STATUS.PAUSED:
            logging.info("Device Resumed")
            self.video._resume_record_video()
            self.audio._resume_record_audio()
            self.leds.clear_status_event()
            self.leds.recording_pattern()
            self.status = STATUS.RECORDING
            return CODE.DEVICE_RESUMED


        elif self.status == STATUS.RECORDING:
            logging.warning("Device already running")
            print("Device already running")
            return CODE.DEVICE_RUNNING
        elif self.status == STATUS.IDLE:
            logging.warning("Device in Idle")
            print("Device in Idle")
            return CODE.DEVICE_IDLE

    """
        @brief Stops the recording process.

        @return A dictionary containing metadata or an error message.

        @details This method stops the recording processes, clears events, and retrieves 
        metadata if the recording was successful.
    """
    def _stop(self) -> dict:
        if self.status == STATUS.PAUSED or self.status == STATUS.RECORDING:
            logging.info("Device Stopped - sending metadata struct")
            
            # Those calls need to be separate from _stop_record_video/audio for make sure that they will set 
            # the event to break the loop before the thread join.
            self.video.set_stop_event()
            self.audio.set_stop_event()
            
            self.video._stop_record_video()
            self.audio._stop_record_audio()
            self.leds._clear_events()
            self.leds.recording_stop_pattern()
            
            self.status = STATUS.IDLE
            if(self.video.video_time > 0):
                meta_data = {'Video':self.get_video_metadata(),'Audio':self.get_audio_metadata()}
                return meta_data    

            else:
                logging.error("Error: Device could not finish record")
                return "Error: Device could not finish record"
        elif self.status == STATUS.IDLE:
            logging.warning("Device already stopped")    
            print("Device already stopped")
            return CODE.DEVICE_STOPPED
        else:
            print("Something goin wrong that should not be able to reach here")
            sys.exit(errno.EACCES)
        

    """
        @brief Retrieves metadata of the recorded video.

        @return A formatted string containing video metadata.

        @details Uses `ffprobe` to extract duration and stream information from the video file.
    """
    def get_video_metadata(self):
        cmd = f'ffprobe {self.dir_path}/{self.video_file_name}'
        out = subprocess.run(cmd, shell=True, check=True, capture_output=True, text=True)
        duration_match = re.search(r"Duration: (\d{2}:\d{2}:\d{2}\.\d{2})", out.stderr)
        duration = duration_match.group(1) if duration_match else "Duration not found"
        stream_match = re.search(r"Stream #\d:\d.*?Video: (.*?)(\n|\Z)", out.stderr)
        stream_info = stream_match.group(1) if stream_match else "Stream info not found"
        meta_data = f'Duration: {duration}\nStream: {stream_info}'
        return meta_data

    """
        @brief Retrieves metadata of the recorded audio.

        @return A formatted string containing audio metadata.

        @details Uses `ffprobe` to extract duration and stream information from the audio file.
    """
    def get_audio_metadata(self):
        cmd = f'ffprobe {self.dir_path}/{self.audio_file_name}'
        out = subprocess.run(cmd, shell=True, check=True, capture_output=True, text=True)
        duration_match = re.search(r"Duration: (\d{2}:\d{2}:\d{2}\.\d{2})", out.stderr)
        duration = duration_match.group(1) if duration_match else "Duration not found"
        stream_match = re.search(r"Stream #\d:\d.*?Audio: (.*?)(\n|\Z)", out.stderr)
        stream_info = stream_match.group(1) if stream_match else "Stream info not found"
        meta_data = f'Duration: {duration}\nStream: {stream_info}'
        return meta_data
    """
        @brief Retrieves the current status of the recording process.

        @return The current status enum.
    """
    def get_status(self):
        return self.status
```

---

## A.4 - Serviço AWS (AWS_Sender.py)

**Localização:** `markoo_firmware/services/AWS_Sender.py`

```python
import boto3
from botocore.exceptions import ClientError, NoCredentialsError
import requests
import json

"""
    @class AWS_Sender
    @brief Handles authentication and file uploads to AWS services.

    @details This class manages authentication with AWS Cognito, 
    requests signed URLs from an API, and uploads files to S3 using 
    the obtained signed URLs.
"""
class AWS_Sender:

    """
        @brief Initializes the AWS sender instance.

        @param region_name AWS region for Cognito authentication (default: 'us-east-1').

        @details This method initializes the Cognito client and other 
        necessary attributes for authentication and file upload.
    """
    def __init__(self, region_name='us-east-1'):
        self.boto3_client = boto3.client('cognito-idp', region_name=region_name)
        self.username = None
        self.password = None
        self.token = None
        self.user_pool = None
        self.client_id = None
        self.api_url = None
        self.signed_url = None


    """
        @brief Sets the user credentials for authentication.

        @param username The user's login username.
        @param password The user's login password.
    """

    def set_user_credentials(self, username: str, password: str) -> None:
        self.username = username
        self.password = password

    """
        @brief Sets the Cognito user pool ID.

        @param user_pool_id The Cognito user pool ID.
    """

    def set_user_pool_id(self, user_pool_id: str) -> None:
        self.user_pool = user_pool_id

    """
        @brief Sets the Cognito client ID.

        @param client_id The Cognito client ID.
    """

    def set_client_id(self, client_id: str) -> None:
        self.client_id = client_id

    """
        @brief Sets the API URL for requesting signed URLs.

        @param api_url The API endpoint URL.
    """

    def set_api_url(self, api_url: str) -> None:
        self.api_url = api_url


    """
        @brief Stores the Cognito authentication token.

        @param token The authentication token obtained from Cognito.
    """

    def set_cognito_token(self, token: str) -> None:
        
        self.token = token

    """
        @brief Authenticates with AWS Cognito and retrieves the ID token.

        @return The authentication token as a string, or None if authentication fails.

        @details This method initiates authentication with Cognito using 
        USER_PASSWORD_AUTH and retrieves the IdToken.
    """

    def get_cognito_token(self) -> str:
        """Authenticate with Cognito and retrieve the token."""
        try:
            response = self.boto3_client.initiate_auth(
                ClientId=self.client_id,
                AuthFlow='USER_PASSWORD_AUTH',
                AuthParameters={
                    'USERNAME': self.username,
                    'PASSWORD': self.password,
                }
            )
            # Armazena apenas o IdToken
            id_token = response['AuthenticationResult']['IdToken']
            self.set_cognito_token(id_token)
            return id_token
        except ClientError as e:
            print(f"An error occurred: {e}")
            return None

    """
        @brief Requests a signed URL from the API.

        @param file_name The name of the file to upload.

        @return True if the signed URL is successfully retrieved, False otherwise.

        @throws ValueError If the authentication token is missing.

        @details This method sends a request to the API to generate a signed URL 
        for uploading a file to S3.
    """
    def set_signed_url(self, file_name: str) -> bool:
        """Request a signed URL from the API."""
        if not self.token:
            raise ValueError("Missing authentication token.")

        body = {
            "queryStringParameters": {
                "file_name": file_name
            }
        }

        headers = {
            "Authorization": self.token
        }

        response = requests.post(self.api_url, json=body, headers=headers)
        if response.status_code == 200:
            json_response = response.json()
            self.signed_url = json.loads(json_response["body"])["signedUrl"]
            print("Signed URL seted to instance")
            return True
        else:
            print("Erro to get signed URL:", response.status_code, response.text)
            return False

    """
        @brief Uploads a file to S3 using a signed URL.

        @param file_path The local path of the file to upload.

        @return True if the file is successfully uploaded, False otherwise.

        @details This method reads a file and uploads it to S3 using 
        a previously obtained signed URL. It handles errors such as 
        missing files or missing credentials.
    """

    def upload_to_s3(self, file_path: str) -> bool:
        """Upload a file to S3 using a signed URL."""
        if not self.signed_url:
            print("Erro: Missing signed URL.")
            return False

        try:
            with open(file_path, 'rb') as data:
                response = requests.put(self.signed_url, data=data)
                if response.status_code == 200:
                    print("Uploaded!")
                    return True
                else:
                    print("Erro to upload:", response.status_code, response.text)
                    return False
        except FileNotFoundError:
            print("File not founded:", file_path)
            return False
        except NoCredentialsError:
            print("Credenials unavailable")
            return False
```

---

## A.5 - Gerenciamento de Armazenamento (Storage.py)

**Localização:** `markoo_firmware/services/Storage.py`

```python
import os
import shutil


"""
    @class DataStorage
    @brief Handles the storage paths for media files.

    @details This class is responsible for managing the directory paths used 
    for storing media-related data.
"""
class DataStorage():

    """
        @brief Initializes the DataStorage class.

        @details Retrieves the media path from the environment variables and 
        initializes attributes for managing client and directory paths.

        @var media_path
            Stores the media directory path retrieved from the environment variables.
        
        @var client_dir
            Placeholder for storing the client-specific directory path.
        
        @var path_dir
            Placeholder for the general storage directory path.
    """
     
    def __init__(self):
        self.media_path = os.getenv("MEDIA_PATH")
        self.client_dir = None
        self.path_dir = None


    """
        @brief Checks if a directory exists.

        @param path_dir The path of the directory to check.

        @return True if the directory exists and is valid, False otherwise.

        @details This method verifies whether the given path exists and 
        is a valid directory.
    """
        
    def check_for_dir(self,path_dir) -> bool:
        return os.path.exists(path_dir) and os.path.isdir(path_dir)


    """
        @brief Sets the client-specific directory path.

        @param client_id The identifier for the client.
        @param session The session identifier.

        @details This method creates a directory name using the client ID and session,
        then constructs the full path by joining it with the media storage path.
    """

    def set_client_dir(self,client_id,session) -> None:
        self.client_dir  = f"{client_id}_data_{session}"
        self.path_dir = os.path.join(self.media_path,self.client_dir)

    
    
    
    """
        @brief Creates the client directory if it does not exist.

        @return True if the directory exists or is successfully created, False otherwise.

        @details This method first checks if the directory already exists. If not, 
        it attempts to create it. If an exception occurs, it prints an error message
        and returns False.
    """
    def create_client_dir(self) -> bool:
        if self.check_for_dir(self.path_dir):
            return True
        else:
            try:
                os.mkdir(self.path_dir)
                return self.check_for_dir(self.path_dir)
            except Exception as error:
                print("An exception occurred while to create directory: ",error)
                return False
            

    """
        @brief Retrieves the current client directory path.

        @return The full path of the client directory.

        @details This method returns the full path of the client directory 
        that was set using `set_client_dir()`.
    """
    def get_path_dir(self):
        return self.path_dir
    
    """
        @brief Retrieves the client directory name.

        @return The name of the client directory.

        @details This method returns the directory name formatted using 
        the client ID and session.
    """
    def get_client_dir(self):
        return self.client_dir
    
    """
        @brief Retrieves the media storage path.

        @return The base media storage path.

        @details This method returns the directory path where media files 
        are stored, as retrieved from the environment variables.
    """
    
    def get_media_path(self):
        return self.media_path
    


    """
        @brief Retrieves storage usage statistics.

        @return A dictionary containing the total and used storage space in gigabytes.

        @details This method uses `shutil.disk_usage()` to retrieve total and used disk space.
        The values are converted to gigabytes and rounded to two decimal places.

        @retval "TOTAL" The total disk space in GB.
        @retval "USED" The used disk space in GB.
    """

    def get_storage_usage(self):
        total, used, free = shutil.disk_usage(self.media_path)
        usage_info = {
            "TOTAL":round((total / (2**30)),2),
            "USED":round((used / (2**30)),2),
        }
        return usage_info
        

    def set_status_file(self, path: str,status: dict):
        file_path = f"{path}/status.txt"
        if os.path.exists(file_path):
            mode = "a"
        else:
            mode = "w"

        with open(file_path,mode) as file:
            try:
                file.write(status)
            except Exception as error:
                print("An exception occurred while to edit status file: ",error)
            

    """
        @brief Retrieves a list of directories in the media storage path.

        @return A list of directory names.

        @details This method lists all directories available within the `media_path`.
    """
    def get_dir_list(self):
        return os.listdir(self.media_path)
    
    
    """
        @brief Retrieves a list of sessions associated with a client.

        @param data A dictionary containing the client ID.

        @return A dictionary with key `"CLIENT_SESSIONS"` containing a list of session directories.

        @details This method scans the media storage directory and collects session directories
        that contain the provided `client_id` in their name.
    """
    def get_client_sessions(self, data:dict):
        list_of_dir = os.listdir(self.media_path)
        client_sessions = []
        for name in list_of_dir:
            if data.get("client_id") in name:
                client_sessions.append(name)
        
        ret = {"CLIENT_SESSIONS":client_sessions}
        return ret



    """
        @brief Retrieves a list of activity files for a specific client session.

        @param data A dictionary containing `"client_id"` and `"session"`.

        @return A list of activity file names, or `"MISSING DIRECTORY"` if the directory is not found.

        @details This method searches for activity files within a client's session folder.
        If the directory does not exist, it returns `"MISSING DIRECTORY"`.
    """
    def get_client_session_activity_list(self,data: dict):
        client = data.get("client_id")
        session = data.get("session")
        try:
            return os.listdir(f"{self.media_path}/{client}_data_{session}")
        except FileNotFoundError:
            return "MISSING DIRECTORY"
        
    """
        @brief Deletes all directories within the media storage path.

        @return True if the cleanup is successful, False otherwise.

        @details This method attempts to remove all directories and their contents 
        inside the `media_path`. It handles errors related to missing folders, 
        permission issues, and other exceptions.

    """
    def full_clean_up(self):
        path = self.media_path
        try:
            for item in os.listdir(path):
                path_to_remove = os.path.join(path,item)
                shutil.rmtree(path_to_remove)

            return True
        except FileNotFoundError:
            print(f"The folder '{path}' does not exist.")
            return False
        except PermissionError:
            print(f"Permission denied: Unable to delete the folder '{path}'.")
            return False
        except Exception as e:
            print(f"An error occurred: {e}")
            return False

    """
        @brief Removes a specific activity file from a client's session directory.

        @param data A dictionary containing `"client_id"`, `"session"`, and `"activity"`.

        @return True if the file is successfully deleted, False otherwise.

        @details This method constructs the expected file name using the provided 
        `client_id`, `session`, and `activity`. It searches for matching files in the session directory
        and deletes them.
    """

    def remove_activity_file(self, data: dict):
        client = data.get("client_id")
        session = data.get("session")
        activity = data.get("activity")
        path = f"{self.media_path}/{client}_data_{session}"
        act = f"{client}_{session}_{activity}"
        list_of_activitys = self.get_client_session_activity_list(data)
        for item in list_of_activitys:
            if act in item:
                item_to_remove = f"{path}/{item}"
                try:
                    os.remove(item_to_remove)
                except FileNotFoundError:
                    print(f"The file '{item}' does not exist.")
                    return False
        return True


    """
        @brief Deletes a specific client session directory.

        @param data A dictionary containing `"client_id"` and `"session"`.

        @return True if the directory is successfully deleted, False otherwise.

        @details This method constructs the path to the client session directory 
        and attempts to delete it. It handles missing directories, permission issues, 
        and other exceptions.
    """
    def remove_dir(self,data: dict):
        client = data.get("client_id")
        session = data.get("session")
        path = f"{self.media_path}/{client}_data_{session}"
        try:
            shutil.rmtree(path)
            print(f"The folder '{path}' has been deleted successfully.")
            return True
        except FileNotFoundError:
            print(f"The folder '{path}' does not exist.")
            return False
        except PermissionError:
            print(f"Permission denied: Unable to delete the folder '{path}'.")
            return False
        except Exception as e:
            print(f"An error occurred: {e}")
            return False
```

---

## A.6 - Utilitários (utils.py)

**Localização:** `markoo_firmware/utils/utils.py`

```python
from fastapi.responses import FileResponse
from datetime import datetime
from enum import Enum
import uuid
import zipfile
import pathlib
import os


def zip_directory(media_path,dir_name,zip_dir_name):
    if not zip_dir_name.endswith(".zip"):
        zip_dir_name += ".zip"
    dir_path = os.path.join(media_path,dir_name)
    zip_file_path = os.path.join(media_path, zip_dir_name)
    try:
        with zipfile.ZipFile(zip_file_path, mode="w") as archive:
            for file_path in pathlib.Path(dir_path).iterdir():
                if file_path.is_file():
                    archive.write(file_path, arcname=file_path.name)
                    print(f"Added {file_path.name} to archive")
        print("Data zipped successfully!")
        return zip_file_path

    except Exception as e:
        print(f"An error occurred while zipping the directory: {e}")
        raise


def delete_zip_file(zip_file_path):
    print(f"Delete zip file in {zip_file_path}")
    os.remove(zip_file_path)
    pass

def check_session_dir(media_path,client_id,session):
    directory = f"{client_id}_data_{session}"
    directory_path = os.path.join(media_path,directory)
    return os.path.exists(directory_path) and os.path.isdir(directory_path)


def create_command_response(info="") -> dict:
    current_time = get_current_time()
    json_file = {
            "device_id":uuid.getnode(),
            "date": current_time,
            "INFO":info, 
    }
    return json_file



def get_current_time():
    return datetime.now().strftime("%Y-%m-%d %H:%M:%S")

class STATUS(Enum):
        IDLE = 0
        RECORDING = 1
        PAUSED = 2
        
class CODE(Enum):
    CAMERA_OPEN_ERROR = 0
    CAMERA_CAPTURE_ERROR = 1
    MICROPHONE_OPEN_ERROR = 2
    MICROPHONE_CAPTURE_ERROR = 3
    WRITE_FILE_VIDEO_ERROR = 4
    WRITE_FILE_AUDIO_ERROR = 5
    CAPTURE_STARTED = 6
    CAPTURE_START_FAIL = 7
    DEVICE_STOPPED = 8
    DEVICE_PAUSED = 9
    DEVICE_RESUMED = 10
    DEVICE_RUNNING = 11
    DEVICE_IDLE = 12
    DISK_FULL_ERROR = 13


class CameraOpen(Exception):
    pass

class VideoThreads(Exception):
    pass

class VideoFrameCapture(Exception):
    pass

class MicrophoneOpen(Exception):
    pass

class AudioFrameCapture(Exception):
    pass

class WriteFile(Exception):
    pass
```

---

## A.7 - Dependências (requirements.txt)

**Localização:** `markoo_firmware/requirements.txt`

```
fastapi==0.111.1
gpiod==2.1.3
netifaces==0.11.0
boto3==1.35.50
uvicorn==0.17.6
requests==2.32.3
PyAudio==0.2.14
adafruit-circuitpython-dht==4.0.5
```

---

*Fim do Anexo A*

