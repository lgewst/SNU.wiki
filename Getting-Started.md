## Overview
Mindless Framework is a 

## Key Concepts

## Interfaces
### Web APIs

### Message
#### **Data Type**
클라이언트와 서버간 주고 받는 메세지는 type, data 두 개의 데이터를 가집니다.

    var message = {type: _message_type, data: _data_type};

* type: 메세지의 종류
* data: 메세지의 텍스트 데이터로, 실제 주고 받는 메세지의 내용

#### **Type**
Mindless Framework 내에서 정의된 메세지의 종류입니다. (추후 확장 가능)
* $mile_id: 마일 웹 앱 처음 실행시 해당 앱에 부여된 고유 id를 보내주는 메세지
* $mile_primary: Primary 기기에서 실행된 앱에 MileURL를 보내서 출력하도록 해주는 메세지
* $mile_secondary: Secondary 기기에서 실행된 앱에 보내서 MileURL을 저장해 두고 추후 Primary로 기능할 수 있도록 사전 작업을 하기 위한 메시지
* $mile_join: 리모트 기기에서 새로 마일 앱이 실행되면 해당 정보를 알려주는 메세지
* $mile_leave: 리모트 기기에서 마일 앱이 종료되었다는 정보를 알려주는 메세지
* $mile_update: 리모트 기기의 앱이 새로 시작되거나 종료되었을 때 현재 활성화된 앱 리스트를 알려주는 메세지 (보통 join/leave 메세지 뒤에 연이어 전송됨)

## Examples
### Example. Simple Chatting Demo
    <html>
    <head>
    <script src="socket.io-1.2.0.js"></script>
    <script src="mindless.js"></script>
    <script>
    window.addEventListener("load", function() {
      MILE.init();
      // When a user presses the enter key
      document.querySelector("#input").addEventListener("keypress", function(e) {
        if (e.keyCode == 13) {
          sendMessage();
        }
      });
      // When a user clicks the send button
      document.querySelector("#button").addEventListener("click", function(e) {
        sendMessage();
      });
    });
    // send the message to other clients
    function sendMessage() {
      var inputText = document.querySelector("#input").value;
      if (inputText != "") {
        MILE.send("chat", inputText);
        document.querySelector("#input").value = "";
      }
    }
    // receive the message from other client
    MILE.on("chat", function(data) {
      document.querySelector("#content").innerHTML += "<li>[chat] " + data + "</li>";
      console.log("[type]: chat, [data]: " + data);
    });
    </script>
    </head>
    <body>
      <div id="content"></div>
      <input id="input"><button id="button">Send</button>
      <div id="bg">
        <div id="url"></div>
      </div>
    </body>
    </html>