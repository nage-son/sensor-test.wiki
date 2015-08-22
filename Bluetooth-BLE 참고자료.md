# Hardware 관련
## Texas Instruments(TI) SensorTag(CC2541)
* [가이드 문서](http://processors.wiki.ti.com/index.php/SensorTag_User_Guide)
* Intel edison과의 연동 참고 - [기술 여행자 블로그](http://arsviator.blogspot.kr/2015/03/sensortag-using-ti-sensortag-in-intel.html)
* 제공 센서

| Sensor | Name | Update | Size per Update | I2C Address | I2C Speed |
|:------:|:----:|:------:|:---------------:|:-----------:|:---------:|  
| IR Temperature | TMP006 | >250ms | 2 x 16bit | 0x44 | <3.4MHz |
| Accelerometer | KXTJ9 | >20ms | 3 x 8bit | 0x0F | <400kHz |
| Gyroscope | IMU-3000 | >0.125ms | 3 x 16bit | 0x68 | <3.4MHz |
| Humidity | SHT21 | N/A | 2 x 16bit | 0x40 | <400kHz |
| Pressure | T5400(C8953A) | >2ms | 2 x 16bit | 0x77 | <3.4MHz |
| Compass | MAG3110 | >12ms | 3 x 16bit | 0x0E | <400kHz |

* 이미지[^ref_sensortag_image]    
![SensorTag](https://docs.google.com/uc?id=0B02RRVY3KrmeZ2YzTmt4SmU0SzQ)  
![SensorTag](https://docs.google.com/uc?id=0B02RRVY3KrmeWlo1VmZ3U2JFUG8)
![SensorTag](https://docs.google.com/uc?id=0B02RRVY3KrmeYWlyV0hjMG1Pa1U)

# Software
## noble / noble-device
캐나다 개발자 [Sandeep Mistry](https://github.com/sandeepmistry?tab=repositories)로 node.js 기반의 Bluetooth / BLE 관련 라이브러리와 샘플 코드가 풍부합니다. [noble](https://github.com/sandeepmistry/noble) / [noble-device](https://github.com/sandeepmistry/noble-device) 부분을 확인하시면 됩니다.

[^ref_sensortag_image]: 이미지 출처는 [기술 여행자 블로그](http://arsviator.blogspot.kr/2015/03/sensortag-using-ti-sensortag-in-intel.html) 입니다.