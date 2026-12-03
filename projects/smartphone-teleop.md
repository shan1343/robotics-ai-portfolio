# 스마트폰 휴머노이드 원격조작

[첫 화면](../README.md) · [교육·활동 시간선](../experience.md)

<p align="center"><img src="images/smartphone-teleop/real-g1-three-phones.jpg" alt="양손과 허리에 스마트폰을 둔 조작자를 따라 갠트리에 매단 실물 G1이 양팔을 벌린 장면"></p>
<p align="center"><sub>(a) 폰 3대를 두는 위치. 양손에 iPhone(L·R), 허리 벨트에 Android 폰(P)을 둡니다. (b) 갠트리에 매단 실물 G1이 폰을 든 조작자의 팔을 따라 움직이는 장면입니다. 논문 Fig. 2이고 얼굴은 흐리게 처리했습니다.</sub></p>

서울대 SHAPE 학부생들이 함께한 팀 연구입니다. 휴머노이드를 원격조작하려면 보통 VR 헤드셋이나 모션캡처 수트가 필요한데, 이 연구에서는 그 자리에 스마트폰을 썼습니다. 양손에 한 대씩 쥐고 허리 벨트에 한 대를 꽂은 폰 3대의 IMU로 사람 자세를 추정하고, 그 자세를 G1 양팔의 목표 관절각으로 바꿔 NVIDIA SONIC 컨트롤러에 보냅니다. 2026년 11월 21일에는 폰 한 대로 G1 오른팔을, 22일에는 폰 3대로 양팔을 움직였습니다. 폰 입력이 끊기면 로봇이 스스로 멈추도록 했습니다. 이 결과를 정리한 논문 「손에 든 스마트폰으로 G1 휴머노이드 상체 원격조작」을 11월 26일 제22회 한국로봇종합학술대회(KRoC 2027)에 제출했고, 지금은 심사 결과를 기다리고 있습니다.

## 맡은 일

- 11월 22일 실험이 끝난 뒤 실험 기록과 수치마다 어디서 나왔는지 모아 원고 구성을 정했습니다. 폰 3대로 실물 G1을 움직인 시연을 중심에 두고, 녹화 데이터로만 해 본 AR 팔꿈치 비교는 사후 분석으로 따로 적었습니다.
- 논문을 써서 제1저자로 제출했습니다.
- 폰 수집 앱부터 자동 정지까지 시스템은 팀이 함께 만들었습니다.

## 실험 장면

<p align="center"><img src="images/smartphone-teleop/run7-replay.gif" alt="폰 3대로 추정한 사람 자세와 G1 팔 목표 자세가 나란히 움직이는 웹 재생 화면"></p>
<p align="center"><sub>11월 22일 마지막 실행 기록을 팀이 만든 웹 재생 화면에서 2배 빠르게 돌렸습니다. 왼쪽은 폰 3대로 추정한 사람 자세, 오른쪽은 G1에 보낸 팔 목표 자세이고, 조작자가 왼팔을 머리 위로 들었다 내리는 구간입니다.</sub></p>

<p align="center"><img src="images/smartphone-teleop/system.png" alt="폰 IMU에서 동기화, IMUCoCo, G1 방향 IK, SONIC으로 이어지는 실시간 경로와 자동 정지 구성도" width="60%"></p>
<p align="center"><sub>논문 Fig. 1. 왼쪽 실선이 실물 로봇에 쓴 실시간 경로입니다. 점선으로 그린 AR 팔꿈치 보정은 녹화 데이터로만 시험했습니다. 폰 입력이 0.2초 넘게 끊기면 전송을 멈추고, 컨트롤러가 로봇을 세웁니다.</sub></p>

## 관련 링크

- [팀 연구 저장소 smartphone-g1-teleop](https://github.com/sesepark/smartphone-g1-teleop)
- [논문 PDF (KRoC 2027 제출본)](https://github.com/sesepark/smartphone-g1-teleop/blob/main/paper/KRoC2027_handheld_smartphone_G1_teleoperation.pdf)
- [실물 G1 실행 웹 재생](https://sesepark.github.io/smartphone-g1-teleop/)
