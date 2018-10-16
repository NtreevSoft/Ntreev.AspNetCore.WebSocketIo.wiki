# WebSocketIo

WebSocketIo 는 HTTP로 제공되는 REST API 를 웹소켓으로도 호출 할 수 있는 환경을 제공합니다. WebSocketIo 로 REST API 를 호출하기 위해 요청과 응답은 정해진 패킷(Packet) 을 통해 통신이 이루어 집니다. 이 패킷은 JSON 객체로 정의할 수 있습니다.

## 요청 패킷(Request Packet)

요청 패킷은 JSON 객체를 문자열로 변환하여 `Data` 속성에 할당합니다.

예시 JSON 객체 구조는 아래와 같습니다.

```json
{
    "id": "",
    "path": "",
    "headers": {
        "key": "value"
    },
    "data": ""
}
```

| Property Name | Type | Required | Description |
|---------------|------|----------|-------------|
| id | string | optional | 요청 Id (Request id) |
| path | string | require | 요청 경로 (Request path) |
| headers | object | optional | 헤더 키/값 (Header Key/Value) |
| data | string | optional| 데이터 (Data) |


## 응답 패킷(Response Packet)

응답 패킷은 JSON 객체로 반환되며, 예시 JSON 구조는 아래와 같습니다.

```json
{
    "id":"",
    "emitName": "",
    "type":0,
    "statusCode":200,
    "data":{
         "key":"value"
    }
}
```

| Property Name | Type | Description |
|---------------|------|-------------|
| id | string or null | 요청한 Id |
| emitName | string or null | 서버에서 발생한 이벤트 이름 |
| type | number | 0: 메시지(Message) 타입 1: 이벤트(Event) 타입 |
| statusCode | number | 응답 코드(Response code) |
| data | object | 응답 데이터(Response data) |