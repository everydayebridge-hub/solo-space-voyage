# 워싱턴 편 — 강의 귀신 — GHOST_WASHINGTON v01

「12시에 만나요」 전용 인물 기준. 제작 담당이 이번에 구체화한 v01이며 사용자 외형 확인 전이다. 실존 배우의 얼굴을 지정하지 않는다.

## 기준 이미지
![GHOST_WASHINGTON 기준 시트](GHOST_WASHINGTON_REF_v01.png)

- [4시점 기준 시트 다운로드](GHOST_WASHINGTON_REF_v01.png)

## 고정 외형
- 인물 ID: `GHOST_WASHINGTON` / 기준 버전: `v01`
- 나이: 성인 남성형, 실제 나이 미상 / 키: 기본 직립형 약 205cm (제작 설계 수치이며 이미지로 실측한 값이 아님)
- 길고 마른 몸통과 비정상적으로 긴 두 팔. 젖은 석판빛 회색 피부, 뒤로 붙은 젖은 검은 머리, 눈 대신 박힌 매끈한 검은 강돌 두 개, 가늘고 넓은 미소. 피·상처·노출된 뼈는 없다.

## 고정 의상 — GW-LOOK01
물에 흠뻑 젖고 낡은 차콜색 18세기풍 무릎 길이 울 외투. 좁은 선깃, 무지의 둔한 금속 단추, 탁한 미색 셔츠 깃, 어두운 무릎바지, 검은 스타킹과 낡은 검은 버클 구두. 군대 문장·계급장·훈장·모자·무기 없음. 특정 실존 군인의 망령으로 단정하지 않는다.

## 능력과 역할
배 밑에 붙어 도하를 방해한다. 아빠의 얼굴·소매·목소리를 흉내 내 아들을 유인한다. 본체는 하나다.

## 연기·등장 연출
목소리→물결이 없는 손→손가락의 어긋난 박자→수면 아래 얼굴 순으로 노출. 강 전체의 손톱 긁는 소리. 본체 공개 전 전신 이미지를 장면에 노출하지 않는다.

## 목소리 방향
아빠를 흉내 낼 때는 FATHER와 동일 배역·동일 음색을 사용하고 물속 잔향만 후처리한다. 별도 괴물 저음으로 바꾸지 않는다. 음원 미제작.

## AI 제작툴 복사용 인물 블록
아래 인물 블록 뒤에 실제 장면·행동·시선·카메라 지시를 붙인다. 이미지는 실제 참조 슬롯에도 첨부한다.

```text
CHARACTER_ID: GHOST_WASHINGTON
CHARACTER_VERSION: v01
WARDROBE_ID: GW-LOOK01
One original terrifying river apparition, GHOST_WASHINGTON, lank 205cm male-shaped body, long thin arms, intact wet slate-gray skin, wet swept-back stringy black hair, smooth wet black river stones replacing both eyes, narrow broad smile. Water-soaked decayed charcoal 18th-century knee-length wool greatcoat, dull metal buttons, murky off-white shirt collar, dark knee breeches, black stockings and worn black buckle shoes. No insignia, medals, hat or weapons. No gore. Preserve the attached creature reference. Default reference form has one head, two arms and five fingers per hand; branching shadow arms are scene-specific effects only.
STYLE: grounded photorealistic live-action cinema; natural anatomy, skin and fabric.
CONTINUITY: keep identity, age, hair, body proportions, garment design and colors. Change only shot-specified expression, pose, lighting and wetness.
REFERENCE_USE: attach GHOST_WASHINGTON_REF_v01.png as the actual character reference. This sheet shows ONE character in multiple views, not multiple people in the scene. A filename or URL in text is NOT an attached reference image.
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
