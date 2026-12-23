# 안녕하세요, 빈유신입니다 👋

컴퓨터인공지능학부 학생입니다. 팀 프로젝트에서 **검토 업무 규칙과 기록**을 설계·구현하고, 테스트로 검증하는 일을 주로 맡았습니다.

**기술 스택:** Python · Kotlin · SQL · Streamlit · Firebase Authentication · Cloud Firestore · pytest · Git/GitHub · JCloud(Ubuntu)

---

## 🫀 Sunnybrook Cardiac MRI 기반 교육용 웹 PACS
> 2026-2 초급프로젝트 Term Project · 3인 팀 (김예찬, 김한울, 빈유신)

심장 MRI(DICOM) 영상을 웹에서 보고, 영상 처리와 AI 분할 결과를 확인한 뒤, **검토자가 판단 근거를 기록으로 남기는** 교육용 영상 관리 시스템입니다. 실제 진단용이 아닌 학습용입니다.

- 🔗 코드: https://github.com/PraiseChanKim/sunnybrook-cardiac-data
- 🌐 배포: http://s.jedutools.io:44045/
- 🎬 시연 영상: https://drive.google.com/file/d/1kIuShWC8U2pwnIUG08R23syZSBYzEimL/view

### 주요 기능
| 구분 | 기능 |
|---|---|
| 영상 | DICOM 조회, Cine 재생, 확대·이동, 좌심실 기능 분석 |
| 영상 처리 | CLAHE, Gaussian Blur, Canny Edge, ROI 분석, 전문가 윤곽 표시 |
| AI | 심장 영역 자동 분할(ONNX), Dice·IoU 성능 검증, LLM 참고 코멘트 |
| 검토 업무 | 역할별 권한(관리·검토·등록), 케이스 배정, 검토 메모, 상태 이력, 요약 리포트 |
| 배포 | JCloud 서버, systemd 서비스, Firebase 로그인 |
