# Human & Robot Bowl Stand

사람 손과 로봇 손이 함께 그릇을 받치는 조립형 3D 프린트 스탠드입니다. 최신 버전은 양쪽 손목을 들어 돌려 분리할 수 있도록 안쪽에 잠금 구조를 넣었습니다.

[최신 STL 8개 및 FreeCAD 파일](https://github.com/mk0000001/human-robot-bowl-stand/releases/tag/v1.0.0) · [전체 릴리스](https://github.com/mk0000001/human-robot-bowl-stand/releases)

### v1.0.0 조립과 분리

- 양쪽 손목 모두 외부에서 보이지 않는 이중 회전 잠금 구조를 사용합니다.
- 그릇을 먼저 내린 뒤 손을 약 1.2 mm 들고 바깥쪽으로 36° 돌린 다음 들어 빼세요. 조립은 이 순서를 역으로 진행합니다.
- 가이드의 공칭 간극은 한쪽 0.17–0.20 mm입니다. CAD에서 확인한 소켓 외벽의 최소 두께는 2.0 mm입니다.
- 베이스 상면에서 그릇 받침면까지 공칭 높이는 350 mm입니다. 이전 버전에서 업그레이드할 경우 손과 전완을 맞는 쌍으로 교체합니다. 베이스와 패드는 재사용할 수 있습니다.
- 양쪽의 CAD 조립·분리 경로를 각 152개 위치에서 확인했습니다. 최신 잠금부의 실제 출력 끼움, 유지 하중과 반복 사용은 아직 시험하지 않았습니다.

### 이전 흰색 PLA 프로토타입

아래 사진은 이전에 실제 출력한 흰색 PLA 프로토타입입니다. 최신 손목 잠금부는 CAD 검증 단계입니다.

<p>
  <img src="photos/prototype-01.png" alt="Earlier white PLA prototype, first photo" width="240">
  <img src="photos/prototype-02.png" alt="Earlier white PLA prototype, second photo" width="240">
  <img src="photos/prototype-03.png" alt="Earlier white PLA prototype, third photo" width="240">
</p>

### 버전별 파일

| 릴리스 | 버전 | STL 수 | 변경 내용 |
|---|---|---:|---|
| [v1.0.0](https://github.com/mk0000001/human-robot-bowl-stand/releases/tag/v1.0.0) | Concealed wrist locks | 8 | 양쪽 손목에 내장된 2중 회전 잠금식 조립 구조. |
| [v0.13.0](https://github.com/mk0000001/human-robot-bowl-stand/releases/tag/v0.13.0) | H2C assembly-checked prototype | 8 | H2C 출력 준비 시점의 조립 간섭을 확인한 이전 프로토타입. |
| [v0.12.0](https://github.com/mk0000001/human-robot-bowl-stand/releases/tag/v0.12.0) | Mechanical palm | 8 | 로봇 손바닥 외형을 기계식으로 다듬은 버전. |
| [v0.11.0](https://github.com/mk0000001/human-robot-bowl-stand/releases/tag/v0.11.0) | Closed wrist socket | 8 | 손목 소켓을 닫힌 외형으로 정리한 버전. |
| [v0.10.0](https://github.com/mk0000001/human-robot-bowl-stand/releases/tag/v0.10.0) | Mechanical wrist | 8 | 로봇 손목 외형을 기계식으로 다듬은 버전. |
| [v0.9.0](https://github.com/mk0000001/human-robot-bowl-stand/releases/tag/v0.9.0) | Rounded robot wrist | 8 | 로봇 손목 주변을 둥글게 다듬은 버전. |
| [v0.8.0](https://github.com/mk0000001/human-robot-bowl-stand/releases/tag/v0.8.0) | Anatomical robot hand | 8 | 사람 손에 가까운 형태의 로봇 손 버전. |
| [v0.7.0](https://github.com/mk0000001/human-robot-bowl-stand/releases/tag/v0.7.0) | Photo-reference robot hand | 8 | 참고 사진을 바탕으로 새로 모델링한 로봇 손 버전. |
| [v0.6.0](https://github.com/mk0000001/human-robot-bowl-stand/releases/tag/v0.6.0) | Atlas GR2 source-hand alternate | 8 | Atlas GR2 소스 손을 사용한 별도 대안 설계. 동봉된 출처 및 라이선스 기록은 해당 손 소스에 적용됩니다. |
| [v0.5.0](https://github.com/mk0000001/human-robot-bowl-stand/releases/tag/v0.5.0) | Print-friendly robot hand | 8 | 로봇 손의 출력성을 고려한 이전 형상. |
| [v0.4.0](https://github.com/mk0000001/human-robot-bowl-stand/releases/tag/v0.4.0) | Compact palm pads | 8 | 손바닥에 맞는 소형 받침 패드 버전. |
| [v0.3.0](https://github.com/mk0000001/human-robot-bowl-stand/releases/tag/v0.3.0) | Atlas-style hardware-free stand | 8 | 외부 아크릴 봉을 없앤 8부품 Atlas 스타일 조립형. |
| [v0.2.0](https://github.com/mk0000001/human-robot-bowl-stand/releases/tag/v0.2.0) | Bowl saddle pads | 2 | 원본 조립용 받침 패드 2개 추가. 전체 출력 세트는 v0.1.0을 함께 사용합니다. |
| [v0.1.0](https://github.com/mk0000001/human-robot-bowl-stand/releases/tag/v0.1.0) | Original STL assembly | 6 | 원본 형상을 사용한 6부품 아크릴 봉 조립형. |

v0.x는 이전 프로토타입 및 대안 설계의 보관본입니다. v0.2.0은 패드 2개를 추가하는 보충 파일입니다.

초기 형상 일부는 제공받은 STL을 바탕으로 수정했습니다. 이 저장소에는 해당 원본의 별도 재배포 조건이 포함되어 있지 않습니다.

## English

This 3D-printable display stand uses a human hand and a robot hand to hold a bowl. The latest release contains eight STL parts, an editable FreeCAD assembly and a CAD verification report.

Remove the bowl before disassembly. Lift each hand about 1.2 mm, turn it outward 36°, then lift it out. Reverse the motion to assemble. The wrist guide has 0.17–0.20 mm nominal clearance per side, and the CAD-checked minimum socket wall is 2.0 mm. The nominal bowl support height is 350 mm above the base top. When upgrading, replace the matching hand and forearm together. The existing bases and pads can be retained.

The photographs show an earlier white PLA prototype. The latest wrist locks have been checked in CAD. Physical fit, retention force and cycle life are still untested. The earliest design uses user-supplied STL geometry. Separate redistribution terms for that source geometry are not included here. The alternate Atlas GR2 release documents the source hand and its license separately.
