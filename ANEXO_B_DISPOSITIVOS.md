# ANEXO B - CÓDIGO-FONTE DOS MÓDULOS DE DISPOSITIVOS

Este anexo contém a listagem completa do código-fonte dos módulos de controle de dispositivos de hardware do sistema MARKOO.

---

## B.1 - Módulo de Captura de Áudio (Audio.py)

**Localização:** `markoo_firmware/devices/Audio.py`

```python
import wave
from dataclasses import dataclass, asdict
import pyaudio
import threading
import queue
from utils.utils import *
import sys
import time


"""
    @class StreamParams
    @brief Stores audio stream parameters.

    @details This dataclass holds configuration settings for the PyAudio stream, 
    including format, channels, sample rate, buffer size, and device index.
"""
@dataclass
class StreamParams:
    format: int = pyaudio.paInt16
    channels: int = 2
    rate: int = 48000
    frames_per_buffer: int = 2048
    input: bool = True
    output: bool = False
    input_device_index: int = None
    

    """
        @brief Converts StreamParams to a dictionary.

        @return A dictionary representation of StreamParams.

        @details This method allows easy unpacking when opening the PyAudio stream.
    """
    def to_dict(self) -> dict:
        return asdict(self)
    
    
"""
    @class Recorder
    @brief Handles the audio recording process.

    @details This class manages audio streaming using PyAudio, handling recording, 
    writing to a WAV file, and controlling recording states.
"""
class Recorder:



    """
        @brief Initializes the Recorder class.

        @details This method initializes the PyAudio stream, event flags, 
        recording threads, and a queue for storing recorded audio data.
    """
    def __init__(self) -> None:
        self.stream_params = StreamParams()
        self._pyaudio = pyaudio.PyAudio()
        self._stream = None
        self._wav_file = None
        self.stop = threading.Event()
        self.pause = threading.Event()
        self.stop.clear()
        self.pause.clear()
        self.event_write = threading.Event()
        self.record_thread = None
        self.write_thread = None
        self._queue = queue.Queue()

        
    """
        @brief Opens the recording resources.

        @throws MicrophoneOpen If the microphone device cannot be found.
        @throws AudioFrameCapture If an error occurs while reading audio frames.

        @details This method searches for the audio device and opens a PyAudio stream.
        If the device is not found or an error occurs while reading frames, 
        an exception is raised.
    """

    def open_recording_resources(self):
       
        self.stream_params.input_device_index = self._find_index_device("dmic_sv")
        if self.stream_params.input_device_index == -1:
            raise MicrophoneOpen(f'Error: Cant find device index')
        else:
            self._stream = self._pyaudio.open(**self.stream_params.to_dict())
        time.sleep(0.1)
        try:
            data = self._stream.read(self.stream_params.frames_per_buffer,exception_on_overflow = False)
        except:
            error = sys.exc_info()[0]
            print(f"Error to read: {error}")
            raise AudioFrameCapture(f"Error to read: {error}")


    """
        @brief Starts the audio recording process.

        @param audio_file_name The name of the output audio file.
        @param path_dir The directory path where the file will be saved.

        @throws VideoThreads If an error occurs while starting audio threads.

        @details This method starts separate threads for recording and writing 
        the audio data into a WAV file.
    """
    def start(self, audio_file_name, path_dir):
        try:
            self.pause.clear()
            self.stop.clear()
            self.record_thread = threading.Thread(target=self.record,daemon=True)
            self.write_thread = threading.Thread(target=self.write_wave_file, args=(audio_file_name, path_dir),daemon=True)
            self.record_thread.start()
            self.write_thread.start()
        except:
            error = sys.exc_info()[0]
            raise VideoThreads(f'Fail to start audio threads: {error}')


    """
        @brief Captures audio frames from the stream.

        @details This method continuously reads audio frames from the PyAudio stream 
        and places them in the queue while the stop event is not set. 
        If the pause event is set, the stream stops temporarily.
    """
    def record(self) -> None:
        while not self.stop.is_set():
            if not self.pause.is_set():
                try:
                    if self._stream.is_stopped():
                        #print("Start stream")
                        self._stream.start_stream()
                    data = self._stream.read(self.stream_params.frames_per_buffer,exception_on_overflow = False)
                    self._queue.put(data)
                except:
                    error = sys.exc_info()[0]
                    print(f"Error to read: {error}")
            else:
                if not self._stream.is_stopped():
                    #print("Stop stream")
                    self._stream.stop_stream()
                else:
                    pass
    """
        @brief Writes recorded audio data to a WAV file.

        @param name The name of the WAV file.
        @param path The directory where the file will be saved.

        @details This method continuously writes queued audio data into a WAV file 
        while the recording is active.
    """
    def write_wave_file(self, name: str, path: str):
        try:
            wave_file = wave.open(f'{path}/{name}', 'wb')
            wave_file.setframerate(self.stream_params.rate)
            wave_file.setnchannels(self.stream_params.channels)
            wave_file.setsampwidth(self._pyaudio.get_sample_size(self.stream_params.format))
            self.event_write.clear()
            while not self.stop.is_set() or not self._queue.empty():
                if not self.pause.is_set():
                    data = self._queue.get()
                    wave_file.writeframes(data)
            wave_file.close()
        except:
            error = sys.exc_info()[0]
            print(f'Error creating or writing to wave file: {error}')
          
    """
        @brief Finds the index of the specified audio device.

        @param dev_name The name of the audio device.

        @return The index of the device, or -1 if not found.

        @details This method iterates through available audio devices to find 
        the one matching the specified name.
    """
    def _find_index_device(self,dev_name: str) -> int:
        for i in range(self._pyaudio.get_device_count()):
            if dev_name in self._pyaudio.get_device_info_by_index(i)["name"]:
                return i
        return -1
    
    """
        @brief Closes the recording resources.

        @details This method stops the audio stream if it is active.
    """
    def _close_recording_resources(self) -> None:
        if self._stream.is_active():
            self._stream.stop_stream()
        
    """
        @brief Stops the audio recording.

        @throws VideoThreads If an error occurs while joining audio threads.

        @details This method waits for the recording and writing threads to finish before stopping.
    """
    def _stop_record_audio(self):
        try:
            self.record_thread.join()
            self.write_thread.join()
        except:
            error = sys.exc_info()[0]
            raise VideoThreads(f'Error to join audio threads: {error}')

    """
        @brief Pauses the recording process.

        @details This method sets the pause event, which temporarily stops capturing audio frames.
    """
    def _pause_record_audio(self):
        self.pause.set()

    """
        @brief Resumes the recording process.

        @details This method clears the pause event, allowing audio frames to be captured again.
    """
    def _resume_record_audio(self):
        self.pause.clear()

    """
        @brief Stops the recording process.

        @details This method sets the stop event, signaling that the recording should stop.
    """
    def set_stop_event(self):
        self.stop.set()
```

---

## B.2 - Módulo de Captura de Vídeo (Video.py)

**Localização:** `markoo_firmware/devices/Video.py`

```python
from utils.utils import *
import time
import threading
from picamera2 import Picamera2
import queue
import subprocess
import sys
import signal

"""
    @class VideoCap
    @brief Handles video capture using the Picamera2 module.

    @details This class is responsible for opening the camera, capturing frames, 
    encoding the video, and writing it to a file using FFmpeg. It also provides 
    functionality to pause, stop, and resume video recording.
"""
class VideoCap():

    """
        @brief Initializes the VideoCap class.

        @details This method initializes the Picamera2 stream, event flags for 
        pause and stop, and sets up threading for video processing.
    """
    def __init__(self):
        self.client_name: str = None
        self.client_num: int = None
        self.queue = queue.Queue()
        self.pause = threading.Event()
        self.stop = threading.Event()
        self.pause.clear()
        self.stop.clear()
        self.update_thread = None
        self.write_thread = None
        self.video_time = 0
        self.stream = Picamera2()
        self.resolution = (1280,720)
        self.stream.configure(self.stream.create_video_configuration(main={"format": 'YUV420', "size": self.resolution}))
        self.video_meta_data: str = None


    """
        @brief Opens the camera recording resources.

        @throws CameraOpen If the camera cannot be initialized.
        @throws VideoFrameCapture If a frame cannot be captured.

        @details This method starts the camera stream and captures an initial frame 
        to verify that video recording can proceed.
    """
    def open_recording_resources(self):
        try:
            self.stream.start() 
        except RuntimeError as error:
            print(f"An exception occurred while try to open the camera: {error}")
            raise CameraOpen(f"An exception occurred while try to open the camera: {error}")
        
        time.sleep(0.1) 
        
        self.frame = self.stream.capture_array()
        if self.frame is None or self.frame.size == 0:
            print("[+] - Cant capture video frame")
            raise VideoFrameCapture(f"An exception occurred while try to capture frame")

    """
        @brief Starts the video recording process.

        @param video_file_name The name of the output video file.
        @param path_dir The directory where the video file will be saved.

        @throws VideoThreads If an error occurs while starting video threads.

        @details This method starts two threads: one for capturing frames and another 
        for encoding and writing the video file.
    """
    def start(self, video_file_name, path_dir):
        try:
            self.pause.clear()
            self.stop.clear()
            self.update_thread = threading.Thread(target=self.update,daemon=True)
            self.write_thread = threading.Thread(target=self.write_file, args=(video_file_name, path_dir),daemon=True)
            self.update_thread.start()
            self.write_thread.start()
        except:
            error = sys.exc_info()[0]
            raise VideoThreads(f'Fail to start video threads: {error}')

    """
        @brief Captures video frames from the camera.

        @details This method continuously captures frames and places them in a queue 
        while the stop event is not set. If the pause event is set, it temporarily stops capturing frames.
    """
    def update(self):
        self.video_time = time.time()
        while not self.stop.is_set():
            if not self.pause.is_set():
                self.frame = self.stream.capture_array()
                try:
                    self.queue.put(self.frame,block=True)
                except:
                    error = sys.exc_info()[0]
                    print(f"An exception occurred while try to capture frame and put on queue: {error}")
        self.video_time = time.time() - self.video_time


    """
        @brief Encodes and writes video frames to a file using FFmpeg.

        @param name The name of the output video file.
        @param path The directory where the file will be saved.

        @throws WriteFile If an error occurs while writing the file.

        @details This method uses FFmpeg to encode the raw frames captured from the camera.
        If an error occurs, FFmpeg is forcefully terminated.
    """
    def write_file(self, name, path):
        ffmpeg_cmd = [
            'ffmpeg',
            '-y',
            '-f', 'rawvideo',
            '-vcodec', 'rawvideo',
            '-pix_fmt', 'yuv420p',
            '-s', "1280x720",
            '-r', "30",
            '-i', '-',
            '-c:v', 'h264_v4l2m2m',
            '-b:v', '2M',
            f"{path}/{name}"
        ]
        
        process = subprocess.Popen(ffmpeg_cmd, stdin=subprocess.PIPE)      
        while not self.stop.is_set() or not self.queue.empty():
            if not self.pause.is_set():
                try:
                    frame = self.queue.get()
                    process.stdin.write(frame.tobytes())
                except:
                    error = sys.exc_info()[0]
                    print(f"Error: unable to encode and write video file: {error}")
                    process.kill()
                    raise WriteFile(f"An exception occurred while trying to write file: {error}")
        process.stdin.close()
        process.send_signal(signal.SIGINT)
        try:
            process.wait(10) 
        except subprocess.TimeoutExpired:
            print("ffmpeg did not terminate, forcing termination.")
            process.kill()


    """
        @brief Returns the most recent captured video frame.

        @return The latest video frame.

        @details This method provides access to the latest frame captured by the camera.
    """        
    def read_frame(self):
        return self.frame
    

    """
        @brief Stops the video recording process.

        @throws VideoThreads If an error occurs while joining threads.

        @details This method waits for the update and write threads to finish before stopping.
    """
    def _stop_record_video(self):
        #print("Call stop video wating for threads join...")
        try:
            self.update_thread.join()
            self.write_thread.join()
        except:
            error = sys.exc_info()[0]
            raise VideoThreads(f'Error to join video threads: {error}')


    """
        @brief Pauses the video recording process.

        @details This method sets the pause event, which temporarily stops capturing frames.
    """
    def _pause_record_video(self):
        self.pause.set()
    """
        @brief Stops the video recording process.

        @details This method sets the stop event, signaling that the recording should stop.
    """
    def set_stop_event(self):
        self.stop.set()
    
    """
        @brief Resumes the video recording process.

        @details This method clears the pause event, allowing frames to be captured again.
    """
    def _resume_record_video(self):
        self.pause.clear()

    """
        @brief Closes the video recording resources.

        @details This method stops the camera stream when recording is complete.
    """
    def _close_recording_resources(self):
       self.stream.stop()
```

---

## B.3 - Sensor de Temperatura e Umidade (DHT_sensor.py)

**Localização:** `markoo_firmware/devices/DHT_sensor.py`

```python
import adafruit_dht
import board
import sys


"""
    @class TempHumSensor
    @brief Handles temperature and humidity readings using the DHT22 sensor.

    @details This class interfaces with the DHT22 temperature and humidity sensor
    via a specified GPIO pin, allowing retrieval of environmental data.
"""

class TempHumSensor():
    
    """
        @brief Initializes the temperature and humidity sensor.

        @param gpio_num The GPIO pin number where the sensor is connected.

        @details This method sets up the DHT22 sensor and prepares it for data readings.
    """
    def __init__(self, gpio_num):
        self.temp = None
        self.humidity = None
        self.gpio_data = gpio_num
        self.dht = adafruit_dht.DHT22(board.D25, use_pulseio=False)
        pass

    """
        @brief Retrieves the current temperature reading.

        @return The temperature in degrees Celsius, or None if an error occurs.

        @details This method reads the temperature from the DHT22 sensor. If an 
        error occurs, it prints the error message and returns None.
    """

    def get_temp(self) -> float:
        try:
            return self.dht.temperature
        except:
            error = sys.exc_info()[0]
            print(f"Error to read: {error}")

    """
        @brief Retrieves the current humidity reading.

        @return The humidity percentage, or None if an error occurs.

        @details This method reads the humidity from the DHT22 sensor. If an error
        occurs, it prints the error message and returns None.
    """

    def get_humidity(self) -> float:
        try:
            return self.dht.humidity
        except:
            error = sys.exc_info()[0]
            print(f"Error to read: {error}")
```

---

## B.4 - Controle de Ventoinha (Fan.py)

**Localização:** `markoo_firmware/devices/Fan.py`

```python
import gpiod
from gpiod.line import Direction, Value
import os


"""
    @class FanControll
    @brief Manages the control of a cooling fan using GPIO.

    @details This class is responsible for turning a fan on and off using 
    a specified GPIO pin. It initializes the fan in an active state by default.
"""

class FanControll():

    """
        @brief Initializes the fan controller.

        @param chip_path The GPIO chip path used for fan control.

        @details This method retrieves the fan GPIO pin from the environment variable,
        configures it as an output, and turns the fan on by default.
    """

    def __init__(self,chip_path):
        self.fan_pin = int(os.getenv("FAN_GPIO_PIN"))
        self.chip_path = chip_path
        self.config = {self.fan_pin: gpiod.LineSettings(direction=Direction.OUTPUT, output_value=Value.ACTIVE)}
        self.fan = gpiod.request_lines(self.chip_path, consumer="Fan",config=self.config)
        self.is_fan_on = True
        self.turn_fan_on()


    """
        @brief Turns the fan on.

        @details This method sets the fan GPIO pin to ACTIVE if it is currently off.
    """

    def turn_fan_on(self):
        if not self.is_fan_on:
            self.fan.set_value(self.fan_pin,Value.ACTIVE)
            self.is_fan_on = True

    """
        @brief Turns the fan off.

        @details This method sets the fan GPIO pin to INACTIVE if it is currently on.
    """

    def turn_fan_off(self):
        if self.is_fan_on:
            self.fan.set_value(self.fan_pin,Value.INACTIVE)
            self.is_fan_on = False


    """
        @brief Retrieves the current fan status.

        @return True if the fan is on, False if it is off.

        @details This method returns the current operational state of the fan.
    """

    def get_fan_status(self) -> bool:
        return self.is_fan_on
```

---

## B.5 - Sistema de Sinalização por LEDs (LedsSignal.py)

**Localização:** `markoo_firmware/services/LedsSignal.py`

```python
import gpiod
import time
import threading
from gpiod.line import Direction, Value
import os

class LedSignal():

    """
        @brief Initializes the class by configuring GPIO pins for status LEDs.

        @param chip_path Path to the GPIO chip to be used.
        
        @details The pins are retrieved from environment variables and configured as inactive outputs.
        Events are created for error, status, and network control.
    """
    def __init__(self,chip_path):
        self.recording_pin = int(os.getenv("RECORDING_PIN"))
        self.error_pin = int(os.getenv("ERROR_PIN"))
        self.network_pin = int(os.getenv("NETWORK_PIN"))
        
        self.lines = [self.recording_pin,self.error_pin,self.network_pin]
        self.config = {self.lines[0]: gpiod.LineSettings(direction=Direction.OUTPUT, output_value=Value.INACTIVE),
                       self.lines[1]: gpiod.LineSettings(direction=Direction.OUTPUT, output_value=Value.INACTIVE),
                       self.lines[2]: gpiod.LineSettings(direction=Direction.OUTPUT, output_value=Value.INACTIVE)}
        
        self.chip_path = chip_path
        self.leds = gpiod.request_lines(self.chip_path, consumer="status led",config=self.config)
        self.error_event = threading.Event()
        self.status_event = threading.Event()
        self.network_event = threading.Event()
        self.error_event.clear()
        self.status_event.clear()
        self.network_event.clear()

    """
        @brief Activates the network status LED.

        @details This method turns on the network status LED, indicating that data is being sent to AWS.
    """
    def sending_aws_pattern(self)-> None:
        self.leds.set_value(self.network_pin,Value.ACTIVE)   
    
    """
        @brief Deactivates the network status LED.

        @details This method turns off the network status LED, indicating that data transmission to AWS has finished.
    """
    def finish_sending_aws_pattern(self)->None:
        self.leds.set_value(self.network_pin,Value.INACTIVE)   

    """
        @brief Blinks the network status LED in a pattern to indicate an AWS transmission error.

        @details The LED blinks three times in quick succession (0.1s on, 0.1s off),
        then waits for 1 second before repeating. This loop continues until the network event is cleared.
    """
    def sending_error_aws_pattern(self)->None:
        self.set_network_event()
        while self.network_event.is_set():
            for _ in range(3):
                self.leds.set_value(self.network_pin,Value.ACTIVE)  
                time.sleep(0.1)
                self.leds.set_value(self.network_pin,Value.INACTIVE)
                time.sleep(0.1) 
            time.sleep(1)



    """
        @brief Blinks the recording LED to indicate a paused recording state.

        @details The recording LED blinks continuously (0.1s on, 0.1s off) 
        until the status event is cleared.
    """
    def recording_pause_pattern(self)-> None:
        self.set_status_event()
        while self.status_event.is_set():
            self.leds.set_value(self.recording_pin,Value.ACTIVE)
            time.sleep(0.1)
            self.leds.set_value(self.recording_pin,Value.INACTIVE)
            time.sleep(0.1)
 
    """
        @brief Turns on the recording LED.

        @details This method activates the recording LED, indicating that recording is in progress.
    """
    def recording_pattern(self)-> None:
        self.leds.set_value(self.recording_pin,Value.ACTIVE)


    """
        @brief Turns off the recording LED.

        @details This method deactivates the recording LED, indicating that recording has stopped.
    """
    def recording_stop_pattern(self)->None:
        self.leds.set_value(self.recording_pin,Value.INACTIVE)


    """
        @brief Briefly blinks the error LED to indicate a camera initialization issue.

        @details The error LED turns on for 0.2s, turns off for 0.2s, and then stops.
    """
    def camera_open_patter(self)-> None:
        self.leds.set_value(self.error_pin,Value.ACTIVE)
        time.sleep(0.2)
        self.leds.set_value(self.error_pin,Value.INACTIVE)
        time.sleep(0.2)


    """
        @brief Blinks the error LED in a pattern to indicate a camera capture issue.

        @details The error LED blinks twice (0.2s on, 0.2s off), then remains off for 1 second.
        This pattern repeats while the error event is set.
    """

    def camera_capture_patter(self)-> None:
        while self.error_event.is_set():
            self.leds.set_value(self.error_pin,Value.INACTIVE)
            self.leds.set_value(self.error_pin,Value.ACTIVE)
            time.sleep(0.2)
            self.leds.set_value(self.error_pin,Value.INACTIVE)
            time.sleep(0.2)
            self.leds.set_value(self.error_pin,Value.ACTIVE)
            time.sleep(0.2)
            self.leds.set_value(self.error_pin,Value.INACTIVE)
            time.sleep(1)

    """
        @brief Blinks the error LED in a pattern to indicate a microphone initialization issue.

        @details The error LED turns on for 1 second, off for 0.5 seconds, then blinks again (0.5s on, 0.5s off).
        This pattern repeats while the error event is set.
    """
    def microphone_open_patter(self)-> None:
        while self.error_event.is_set():
            self.leds.set_value(self.error_pin,Value.INACTIVE)
            self.leds.set_value(self.error_pin,Value.ACTIVE)
            time.sleep(1)
            self.leds.set_value(self.error_pin,Value.INACTIVE)
            time.sleep(0.5)
            self.leds.set_value(self.error_pin,Value.ACTIVE)
            time.sleep(0.5)
            self.leds.set_value(self.error_pin,Value.INACTIVE)
            time.sleep(1)
    
    """
        @brief Blinks the error LED in a pattern to indicate a microphone capture issue.

        @details The error LED blinks (0.5s on, 1s off, 1s on, 1s off, 0.5s on, 0.5s off).
        This pattern repeats while the error event is set.
    """
    def microphone_capture_patter(self)-> None:
        while self.error_event.is_set():
            self.leds.set_value(self.error_pin,Value.INACTIVE)
            self.leds.set_value(self.error_pin,Value.ACTIVE)
            time.sleep(0.5)
            self.leds.set_value(self.error_pin,Value.INACTIVE)
            time.sleep(1)
            self.leds.set_value(self.error_pin,Value.ACTIVE)
            time.sleep(1)
            self.leds.set_value(self.error_pin,Value.INACTIVE)
            time.sleep(0.5)

    """
        @brief Blinks the error LED in a pattern to indicate a file writing issue.

        @details The error LED blinks four times in quick succession (0.2s on, 0.2s off).
        This pattern repeats while the error event is set.
    """        
    def write_file_patter(self)-> None:
        while self.error_event.is_set():
            self.leds.set_value(self.error_pin,Value.INACTIVE)
            self.leds.set_value(self.error_pin,Value.ACTIVE)
            time.sleep(0.2)
            self.leds.set_value(self.error_pin,Value.INACTIVE)
            time.sleep(0.2)
            self.leds.set_value(self.error_pin,Value.ACTIVE)
            time.sleep(0.2)
            self.leds.set_value(self.error_pin,Value.INACTIVE)
            time.sleep(0.2)
    
    """
        @brief Displays a startup LED sequence.

        @details This method activates the error, recording, and network LEDs sequentially 
        with a 0.5s delay between each. After all LEDs are turned on, they are turned off,
        followed by a brief 0.1s delay before reactivating the network LED.
    """
    def set_app_start_service(self):
        self.leds.set_value(self.error_pin,Value.ACTIVE)
        time.sleep(0.5)
        self.leds.set_value(self.recording_pin,Value.ACTIVE)
        time.sleep(0.5)
        self.leds.set_value(self.network_pin,Value.ACTIVE)
        time.sleep(0.5)
        self.leds.set_value(self.network_pin,Value.INACTIVE)
        self.leds.set_value(self.error_pin,Value.INACTIVE)
        self.leds.set_value(self.recording_pin,Value.INACTIVE)
        time.sleep(0.1)
        self.leds.set_value(self.network_pin,Value.ACTIVE)
        
    """
        @brief Clears all event flags.

        @details This private method resets the error, status, and network events, ensuring 
        that all active states are cleared.
    """    
    def _clear_events(self):
        self.error_event.clear()
        self.status_event.clear()
        self.network_event.clear()

    """
        @brief Sets all event flags.

        @details This private method activates the error, status, and network events, signaling 
        that these conditions are currently active.
    """
    def _set_events(self):
        self.error_event.set()
        self.status_event.set()
        self.network_event.set()

    """
        @brief Clears the status event flag.

        @details This method resets the status event, indicating that the corresponding
        condition is no longer active.
    """

    def clear_status_event(self):
        self.status_event.clear()
        
    """
        @brief Clears the error event flag.

        @details This method resets the error event, indicating that the error condition
        has been resolved.
    """
    def clear_error_event(self):
        self.error_event.clear()
        
    """
        @brief Clears the network event flag.

        @details This method resets the network event, indicating that any network-related 
        status changes have been addressed.
    """
    def clear_network_event(self):
        self.network_event.clear()

    
    
    """
        @brief Sets the network event flag.

        @details This method activates the network event, indicating that a network-related 
        process is currently running.
    """
    def set_network_event(self):
        self.network_event.set()

    """
        @brief Sets the status event flag.

        @details This method activates the status event, signaling that a status-related 
        process is ongoing.
    """

    def set_status_event(self):
        self.status_event.set()
    
    """
        @brief Sets the error event flag.

        @details This method activates the error event, indicating that an error condition
        is currently present.
    """
    def set_error_event(self):
        self.error_event.set()
```

---

*Fim do Anexo B*

