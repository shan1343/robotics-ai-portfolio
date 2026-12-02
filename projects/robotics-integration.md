# Humanoid Challenge 개발 기록

[첫 화면](../README.md) · [환경·인터페이스 기술 설명](../code/robotics/ENVIRONMENT_AND_TEST_EVIDENCE.md)

**2026년 5–6월 · ROBOTIS AI Worker, ROS 2 Jazzy, MoveIt 2, RViz, Python, Docker, TF, TRAC-IK**

이 과제에서 제가 맡은 일은 로봇이 보고 있는 물체 상태와 MoveIt 2의 Planning Scene을 맞추는 것이었습니다. 작업대와 부품의 충돌 객체, 그리퍼의 부착·해제 상태를 잇다 보니 부착 명령이 빠지는 문제, IK 플러그인이 올라오지 않는 문제, 로봇이 움직이면 책상도 같이 움직이는 좌표계 문제를 만났습니다. 고친 과정과 시험 내용은 5~6월 개발일지에 적어 두었습니다.

팀 전체 작업과 대회 사진은 [팀 쇼케이스 저장소](https://github.com/sesepark/ai-worker-humanoid-challenge)에 있습니다.

<table>
<tr>
<td width="57%"><img src="images/ai-worker/competition-floor.jpg" alt="2026 휴머노이드 챌린지 경기장"></td>
<td width="43%"><img src="images/ai-worker/leader-arm.jpg" alt="리더 암을 멘 조작자"></td>
</tr>
<tr>
<td><sub>2026 휴머노이드 챌린지 경기장. 사람 얼굴은 흐림 처리했습니다.</sub></td>
<td><sub>리더 암을 메고 AI Worker를 원격 조작하는 팀원</sub></td>
</tr>
</table>

## 작업 흐름

```mermaid
flowchart LR
  A[작업대·부품·Zone] --> P[MoveIt Planning Scene]
  G[그리퍼 현재 상태] --> T[부착·해제 판정]
  T --> P
  R[ROS 2 토픽·관절 상태] --> M[MoveItClient]
  P --> M
  F[TF 좌표계·IK 실행 환경] --> M
  M --> E[계획·실행 시험]
```

## 5월 22일 · 닫힌 그리퍼의 부착 누락

기존 노드는 그리퍼가 열림에서 닫힘으로 바뀌는 순간에만 attach를 요청했습니다. 그래서 그리퍼를 이미 닫은 채로 물체에 다가가면 새 닫힘 신호가 없어 부착 명령이 빠졌습니다. 가장 가까운 물체와 지금 그리퍼 상태를 주기적으로 보고, 같은 요청이 이미 대기열에 있으면 다시 넣지 않도록 고쳤습니다.

```python
# 원본 변경의 동작을 설명하는 의사코드
if nearby_object and gripper_closed:
    if not attach_request_pending:
        enqueue_attach_request()
```

| 당시 변경 | 값과 이유 |
|---|---|
| 닫힘·열림 임계값 | `0.50→0.35`, `0.40→0.25`. 시뮬레이션 그리퍼 값이 0.41 근처를 넘지 않았음 |
| Zone A/C의 부착 후보 거리 | 각각 `0.08→0.15 m`, `0.12→0.15 m`. 그리퍼 끝과 부품 사이가 0.10 m 안팎이었음 |
| 데모 초기화 | `spin_once(timeout_sec=0.05)`를 최대 20회 불러 첫 joint-state callback 처리 |

개인 커밋 `8fc3c96f12d41f6593e6cf514de36c2852e58dd3`의 `tests/competition_manager_node.py`, `demo_0519.py`, `demo_grasp.py`에 남은 변경입니다. 값은 시뮬레이션 장면의 부착 판정 임계값입니다. 팀 코드를 바탕으로 AI 구현 도움을 받아 고쳤습니다.

## 5월 25일 · 작업 환경을 충돌 장면으로 구성

RViz marker는 화면 표시용이고, CollisionObject는 경로계획이 실제로 피하는 환경입니다. `environment.py` 작업본에서 Zone A–D의 작업대, 다리, 상자, 부품을 box와 cylinder로 등록하고 지우는 경로를 만들었습니다. 구역이 바뀌면 이전 객체를 치우고 새 객체를 넣으며, 집거나 놓을 때 attach/detach 상태를 바꾸는 구조입니다.

좌우 팔이 같은 Planning Scene에 add/remove를 따로 보내면 순서가 엇갈릴 수 있어서, 환경 등록을 publisher 하나로 모았습니다. 이후 개발일지에는 작업본의 `client.moveit2_r`와 실제 인터페이스의 `_moveit_r` 이름이 맞지 않는 오류도 적혀 있어, 이 조합이 그대로 돌아갔는지는 알 수 없습니다.

## 6월 2일 · IK 의존성과 작업공간 시험

처음 팔 계획 시험은 전부 실패했습니다. 설정 파일에는 TRAC-IK가 지정돼 있었는데, 컨테이너 로그에 `trac_ik_kinematics_plugin failed to load`가 찍혀 있었습니다. 플러그인을 설치하고 계획 프로세스를 다시 띄우자 대부분의 계획이 성공하기 시작했습니다.

| 당시 mock hardware / 계획 시험 | 결과 |
|---|---|
| 연결·FK·입력 검사 `test_moveit_client` | 모두 통과 |
| 팔 계획 `test_arm_motion` | 플러그인 설치 전에는 모두 실패, 설치 후 대부분 성공 |
| 경계 포즈 `test_workspace_d` | 닿는 범위의 경계를 넓혀 가며 시험 |

위치와 pitch를 함께 바꿔 보며 어디까지 닿는지 살폈고, `is_pose_safe()` 초안을 만들었습니다. 예를 들어 x=0.150 m, pitch 약 20°가 당시 환경에서 본 경계 조건이었습니다. 계획 프로세스보다 데모를 먼저 켜서 `robot_description`을 찾지 못하는 실행 순서 문제도 있었습니다.

## 6월 3일 · 팀 모듈의 인터페이스 맞추기

| 항목 | 변경·점검 |
|---|---|
| 활성 작업 토픽 | `/active_zone` → `/active_mission` |
| 노드 이름 | `competition_manager` → `manipulator_state` |
| 노드 생성 | `MoveItClient(node)`와 초기화·수명주기 |
| 작업대 | `config/desk.yaml`, `setup_desk/remove_desk` |

System 팀의 변경에 맞춰 환경·그리퍼·행동 모듈의 토픽, 이름, 인자와 상태를 고쳤습니다.

## 6월 25일 · 이동하는 로봇과 고정된 책상

환경 객체를 `base_link` 기준으로만 두면 로봇이 움직일 때 책상과 장애물도 따라 움직이는 것처럼 보입니다. `planning_scene.py` 작업본에서 `odom←base_link` TF로 물체 좌표를 바꿔 고정 좌표계에 두려고 했습니다. 커밋하지 않은 작업본이라, 이동 후 실물 시험과 팀 main 반영까지는 가지 못했습니다. TF를 못 읽을 때 base 좌표를 그대로 쓰는 처리도 더 손봐야 할 부분입니다.

## 팀 실물 시험

경로계획 시험과 따로, 팀원들과 AI Worker 실물로 물체를 집고 너트를 다른 위치까지 옮기는 작업을 시험했습니다. 목표 위치에 내려놓는 단계까지는 끝내지 못했습니다.

그리퍼와 초기화 수정, 충돌 환경과 인터페이스 통합, IK·TF 오류 추적을 맡았고 팀 실물 시험에 함께했습니다. 구현에는 AI 도움을 받았고, 로봇과 기반 프레임워크는 팀 자산입니다. 팀 소스와 patch 원문 대신 [기술 설명과 시험 기록](../code/robotics/ENVIRONMENT_AND_TEST_EVIDENCE.md)을 공개했습니다.
