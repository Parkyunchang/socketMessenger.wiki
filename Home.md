# 다자간 채팅간에 다양한 기능 구현
## 구현기능 (5.28일)
1. 기본적인 실시간 채팅 및 GUI
2. 본인의 음성을 text로 변환
3. 언어 번역(KOR-EN,KOR-JP만 구현)
4. 특정 명령어 입력시 특수작동
5. 채팅 내용을 TTS로 읽음

## 이전버전과 달라진점
1.본인의 음성을 text로 변환 기능추가
2.언어 번역(KOR-EN,KOR-JP만 구현) 기능추가
3.채팅 내용을 TTS 읽음 기능추가
4.이모티콘 삭제
 
# 커밋

## 커밋시기
1. 4.28일 최초 커밋
2. 5.22일 최종 커밋
# 사용언어
 * 파이썬

# 사용한 모듈 및 역할

## PyQt5
*from PyQt5 import QtCore \n
*from PyQt5.QtWidgets import *
*from PyQt5.QtCore import QThread, pyqtSignal, pyqtSlot, Qt
*from PyQt5.QtWidgets import QMessageBox
인터페이스를 나타내기 위해 사용한 모듈

## 소켓
*import socket
통신간의 소켓을 이용하기 위한 모듈
### SPEECH TO TEXT
* import speech_recognition as sr
마이크로 입력한 음성은 text로 변환

## 번역
* from googletrans import Translator
구글번역기를 통한 번역작업

# 차후 추가를 원하는 기능
## 실시간 음성채팅
관련 링크 : https://github.com/Jadezzz/UDP_VoiceChat
## 화면 공유
관련 링크 : https://github.com/qijungu/screenshare

#참고자료

## SPEECH TO TEXT
https://github.com/gowilango/SpeechRecognition/blob/master/SpeechRecognition.py

## 언어번역
https://github.com/Chance0305/Python-GoogleTranslator

## TTS
https://github.com/RaiyyanAlif/Pyttsx3

#개선점

## 번역문제
특정조건을 만족시키지 못하고 언어번역시 종료됨

## TTS문제
다른 클라이언트에서 TTS가 들리지않음 입력자 클라이언트에서만 TTS재생
