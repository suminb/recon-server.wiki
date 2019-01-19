[Recon Agent](https://github.com/suminb/recon-agent)가 준비되면 우리가 원하는 형식으로 데이터를 모을 수 있지만, 그 전까지는 [Wifi Collector](https://play.google.com/store/apps/details?id=net.nirsoft.wificollector&hl=en) 안드로이드 앱을 이용해서 데이터를 모을 계획이기 때문에 일단은 그들의 형식을 따르기로 합니다.

데이터는 `.csv` 형식으로 수집되며, 다음과 같은 형식을 띄고 있습니다.

### 수집된 데이터의 예 (CSV)

```
Name,Address,Company,Signal Level,Frequency,Channel,Security,Cipher,BSS Type,WPS Support,Time,Longitude,Latitude
SKY25E78,70:50:AF:2F:98:BD,,-59,2462,11,WPA2-PSK,CCMP,Infrastructure,Yes,6/16/18 01:15:32 AM,-0.15902,51.5236
SKY9E77F,20:47:ED:37:C0:E6,,-85,2462,11,WPA2-PSK,CCMP,Infrastructure,Yes,6/16/18 01:14:06 AM,-0.15902,51.5236
SKY9E77F,0C:F9:C0:B9:A3:F6,,-70,2412,1,WPA2-PSK,CCMP,Infrastructure,Yes,6/16/18 12:57:51 AM,-0.15902,51.5236
BTWifi-X,3A:35:FB:9D:92:9E,,-78,2412,1,WPA2-EAP,CCMP,Infrastructure,No,6/16/18 12:51:44 AM,-0.1589,51.52361
```

### 수집된 데이터의 예 (테이블)

조금 더 알아보기 쉽게 테이블로 정리해보겠습니다.

| Name     | Address           | Company | Signal Level | Frequency | Channel | Security | Cipher | BSS Type       | WPS Support | Time                | Longitude | Latitude | 
|----------|-------------------|---------|--------------|-----------|---------|----------|--------|----------------|-------------|---------------------|-----------|----------| 
| SKY25E78 | 70:50:AF:2F:98:BD |         | -59          | 2462      | 11      | WPA2-PSK | CCMP   | Infrastructure | Yes         | 6/16/18 01:15:32 AM | -0.15902  | 51.5236  | 
| SKY9E77F | 20:47:ED:37:C0:E6 |         | -85          | 2462      | 11      | WPA2-PSK | CCMP   | Infrastructure | Yes         | 6/16/18 01:14:06 AM | -0.15902  | 51.5236  | 
| SKY9E77F | 0C:F9:C0:B9:A3:F6 |         | -70          | 2412      | 1       | WPA2-PSK | CCMP   | Infrastructure | Yes         | 6/16/18 12:57:51 AM | -0.15902  | 51.5236  | 
| BTWifi-X | 3A:35:FB:9D:92:9E |         | -78          | 2412      | 1       | WPA2-EAP | CCMP   | Infrastructure | No          | 6/16/18 12:51:44 AM | -0.1589   | 51.52361 | 

### 각 필드의 의미

| Field        |  Value             |  Type                   | 
|--------------|--------------------|-------------------------| 
| Name         |  SSID              |  `str`                  | 
| Address      |  MAC 주소            |  `str` (or 48-bit blob) | 
| Company      |  (뭔지 잘 모르겠음)       |  `str`                  | 
| Signal Level |  신호 강도 (아마도 dB 단위) |  `int`                  | 
| Frequency    |  주파수 (MHz 단위로 보임)  |  `int`                  | 
| Channel      |  와이파이 채널           |  `int`                  | 
| Security     |  암호화 규격            |  `enum` or `str`        | 
| Cipher       |  ?                 |  `enum` or `str`        | 
| BSS Type     |  ?                 |  `enum` or `str`        | 
| WPS Support  |  ?                 |  `bool`                 | 
| Time         |  데이터가 수집된 시간       |  `datetime`             | 
| Longitude    |  경도                |  `float`                | 
| Latitude     |  위도                |  `float`                | 


