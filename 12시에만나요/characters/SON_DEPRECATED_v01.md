# 사용 제외 — 이전 임의 생성 가족 v01

사용자 지시로 현재 제작에서 제외했다. 원문 개발 이력 보관용이며 아래 정의와 이미지로 새 장면을 만들지 않는다. 현재 기준은 ACTIVE_CHARACTERS.json의 v02다.

---

# 아들 — SON v01

「12시에 만나요」 전용 인물 기준. 제작 담당이 이번에 구체화한 v01이며 사용자 외형 확인 전이다. 실존 배우의 얼굴을 지정하지 않는다.

## 기준 이미지
![SON 기준 시트](SON_REF_v01.png)

- [4시점 기준 시트 다운로드](SON_REF_v01.png)

## 고정 외형
- 인물 ID: `SON` / 기준 버전: `v01`
- 나이: 10세 / 키: 140cm (제작 설계 수치이며 이미지로 실측한 값이 아님)
- 한국인 남자아이. 부드러운 타원형 얼굴, 짙은 갈색 아몬드형 눈, 귀가 드러나는 짧은 검은 머리와 눈썹 위의 자연스러운 앞머리. 정상적인 어린이 체형. 안경 없음.

## 고정 의상 — SON-LOOK01
무지 머스터드 노란 후드티, 앞을 연 짙은 남색 퀼팅 지퍼 조끼, 차콜 일자 바지, 흰 밑창의 아이보리 로우톱 운동화. 왼쪽 손목에 무지 버건디 디지털 시계.

## 능력과 역할
유일하게 귀신을 볼 수 있다. 위치·방향·타이밍을 부모에게 알려준다. 직접 타격하거나 방어 능력을 추가하지 않는다.

## 연기·등장 연출
먼저 눈과 호흡이 멈추고, 무서워도 귀신을 끝까지 관찰한다. 과장된 익살이나 성인처럼 능숙한 태도는 피한다.

## 목소리 방향
한국어 모국어 남자아이의 맑은 중음. 공포 때 숨을 삼키고 지시는 짧고 명확하게. 아직 고정 음성 파일은 미제작.

## AI 제작툴 복사용 인물 블록
아래 인물 블록 뒤에 실제 장면·행동·시선·카메라 지시를 붙인다. 이미지는 실제 참조 슬롯에도 첨부한다.

```text
CHARACTER_ID: SON
CHARACTER_VERSION: v01
WARDROBE_ID: SON-LOOK01
A fictional 10-year-old Korean boy, 140cm, softly oval youthful face, dark brown almond eyes, short straight black hair with a natural fringe above eyebrows and visible ears. Muted mustard plain hoodie, open deep navy quilted zip vest, charcoal straight trousers, off-white low-top sneakers; plain burgundy digital watch on LEFT wrist. Preserve the attached SON reference face, age, proportions, haircut and costume exactly.
STYLE: grounded photorealistic live-action cinema; natural anatomy, skin and fabric.
CONTINUITY: keep identity, age, hair, body proportions, garment design and colors. Change only shot-specified expression, pose, lighting and wetness.
REFERENCE_USE: attach SON_REF_v01.png as the actual character reference. This sheet shows ONE character in multiple views, not multiple people in the scene. A filename or URL in text is NOT an attached reference image.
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
