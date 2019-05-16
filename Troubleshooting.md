According to the two tutorials below, we followed all the step necessary to set up the Google Voice Assitant on our Raspberry Pi. However, we ran into the same issue that is currently open for the SDK for Python: https://github.com/googlesamples/assistant-sdk-python/issues/316#issue-396547155
https://stackoverflow.com/questions/55801594/google-assistant-api-stopped-responding-to-ok-google-stuck-on-media-state-idl

Tutorials:
1. https://pimylifeup.com/raspberry-pi-google-assistant/
2. https://maker.pro/raspberry-pi/projects/raspberry-pi-google-assistant-with-custom-device-actions?fbclid=IwAR1O_yKrWgmfScliLDvd20ElMpBcti5vlp6XwSr8JMmBsHLtHI-bTO4e5M0

The part that does not work is the hotword. We tried adjusting the microphone level like suggested by Google's Dev page: https://developers.google.com/assistant/sdk/guides/library/troubleshooting#hotword
That did not work, either.

We also tried to just use the Google Speech API from this info doc: https://pythonspot.com/speech-recognition-using-google-speech-api/, but PyAudio does not install correctly, either.

Sometimes segmentation faults also came up: https://stackoverflow.com/questions/50440960/google-assistant-on-raspberry-pi-segmentation-fault, but this was a far less often error.

--
# The GOOD Part!
googlesamples-assistant-pushtotalk *does* work (even with the microphone and speaker) so we are running with that.