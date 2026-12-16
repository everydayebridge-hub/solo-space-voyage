# 파스퇴르 편 — 검은 옷의 여자 — GHOST_PASTEUR v01

「12시에 만나요」 전용 인물 기준. 제작 담당이 이번에 구체화한 v01이며 사용자 외형 확인 전이다. 실존 배우의 얼굴을 지정하지 않는다.

## 기준 이미지
![GHOST_PASTEUR 기준 시트](GHOST_PASTEUR_REF_v01.png)

- [4시점 기준 시트 다운로드](GHOST_PASTEUR_REF_v01.png)

## 고정 외형
- 인물 ID: `GHOST_PASTEUR` / 기준 버전: `v01`
- 나이: 성인 여성형, 실제 나이 미상 / 키: 기본 직립형 약 190cm (제작 설계 수치이며 이미지로 실측한 값이 아님)
- 몹시 마른 긴 실루엣. 검은 머리를 가운데로 가르고 낮게 단단히 묶은 번. 밀랍처럼 창백하고 매끈한 얼굴에 눈·눈썹·코가 없고 입만 있다. 베일을 씌운 얼굴이 아니다. 피부 손상이나 피는 없다.

## 고정 의상 — GP-LOOK01
1885년 프랑스 배경의 무광 검정 긴소매 바닥 길이 드레스. 목을 완전히 덮는 높은 선깃, 불투명한 몸판, 검은 천싸개 중앙 단추, 주름 잡힌 긴 치마, 단추 소매 밖으로 나온 맨손. 치맛단 아래 검은 낮은 굽 앵클부츠. 흰 앞치마·흰 칼라·모자·장갑·장신구 없음.

## 능력과 역할
조제프의 어깨에 붙고 길게 뻗은 팔로 연구실을 방해한다. 어머니나 아빠의 목소리를 흉내 낸다. 질병의 원인이 아니라 치료 시작을 방해하는 창작 존재다.

## 연기·등장 연출
문 아래 치맛자락과 가까워지는 발소리의 불일치→아이들 뒤의 구두→몸과 반대로 돌아오는 머리→입뿐인 얼굴. 늘어난 키와 눈높이에 남는 입은 퇴치 장면 전용 변형이다.

## 목소리 방향
조제프 어머니 또는 FATHER의 실제 배역 음성을 재사용하고 공간감만 조절한다. 해당 음원은 미제작.

## AI 제작툴 복사용 인물 블록
아래 인물 블록 뒤에 실제 장면·행동·시선·카메라 지시를 붙인다. 이미지는 실제 참조 슬롯에도 첨부한다.

```text
CHARACTER_ID: GHOST_PASTEUR
CHARACTER_VERSION: v01
WARDROBE_ID: GP-LOOK01
One original faceless woman-shaped apparition, GHOST_PASTEUR, extremely slender 190cm silhouette, pale waxy intact facial skin with NO eyes, eyebrows or nose, ONLY a narrow mouth. Black center-parted hair in a tight LOW BUN, no veil. Matte black circa-1885 French floor-length long-sleeved dress, HIGH closed standing collar, opaque fitted bodice, small black fabric-covered center-front buttons, gathered full skirt, bare pale hands, black low-heel ankle boots. No white apron, trim, gloves, hat or jewelry, no gore. Preserve the attached creature design and costume; extreme neck rotation, body elongation and extended arms only when explicitly required by the shot.
STYLE: grounded photorealistic live-action cinema; natural anatomy, skin and fabric.
CONTINUITY: keep identity, age, hair, body proportions, garment design and colors. Change only shot-specified expression, pose, lighting and wetness.
REFERENCE_USE: attach GHOST_PASTEUR_REF_v01.png as the actual character reference. This sheet shows ONE character in multiple views, not multiple people in the scene. A filename or URL in text is NOT an attached reference image.
SHOT: [여기에 장소·행동 순서·화면 좌우·시선 대상·카메라·끝 자세를 작성]
```

## 연속성·검수
- 같은 장면의 앞뒤 컷에서 얼굴, 헤어, 의상, 소품 소유자, 젖음과 오염 정도를 연결한다.
- 인물이 보는 휴대폰·사진은 앞면이 배우를 향하고 뒷면이 카메라를 향한다. 관객용 인서트는 별도다.
- 손가락·손·발·접촉·시선·인물 수를 시작·중간·끝 프레임에서 비교한다.
- 의상 변경 시 기존 파일을 덮어쓰지 말고 새 LOOK ID와 기준 이미지를 만든다.
- v01 이미지의 허용 범위는 생성 이미지 대조 후 `QA_v01.md`에 기록한다. 키·회전·초자연 효과는 시트만으로 검증 완료했다고 하지 않는다.

## 버전 관리
v01 기준은 보존한다. 수정은 v02와 변경 이유를 추가하고, 제작 장면에는 사용 버전을 명시한다. [전체 사용법](README.md)
