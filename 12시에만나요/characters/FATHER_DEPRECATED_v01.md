# 사용 제외 — 이전 임의 생성 가족 v01

사용자 지시로 현재 제작에서 제외했다. 원문 개발 이력 보관용이며 아래 정의와 이미지로 새 장면을 만들지 않는다. 현재 기준은 ACTIVE_CHARACTERS.json의 v02다.

---

# 아빠 — FATHER v01

「12시에 만나요」 전용 인물 기준. 제작 담당이 이번에 구체화한 v01이며 사용자 외형 확인 전이다. 실존 배우의 얼굴을 지정하지 않는다.

## 기준 이미지
![FATHER 기준 시트](FATHER_REF_v01.png)

- [4시점 기준 시트 다운로드](FATHER_REF_v01.png)

## 고정 외형
- 인물 ID: `FATHER` / 기준 버전: `v01`
- 나이: 41세 / 키: 182cm (제작 설계 수치이며 이미지로 실측한 값이 아님)
- 한국인 남성. 넓은 어깨와 자연스러운 근육질 체형, 각진 타원형 얼굴, 짙은 갈색 눈, 곧고 짙은 눈썹. 옆머리를 짧게 정리한 검은 짧은 사이드 파트 헤어. 면도한 얼굴, 안경 없음.

## 고정 의상 — FATHER-LOOK01
앞을 연 엉덩이 길이 짙은 올리브 필드 재킷, 무지 오트밀색 크루넥 니트, 딥 차콜 일자 바지, 짙은 갈색 가죽 레이스업 앵클부츠. 모자·장갑·시계·장신구 없음.

## 능력과 역할
귀신을 때릴 수 있으나 보지는 못한다. 아들의 좌표와 타이밍이 있어야 정확히 타격한다.

## 연기·등장 연출
보호하려고 먼저 움직이던 아버지. 아들의 말을 믿고 기다리는 변화가 핵심. 영웅 포즈나 상시 분노 표정을 피한다.

## 목소리 방향
한국어 모국어 성인 남성의 따뜻한 중저음. 긴박할 때도 발음은 분명하게. 아직 고정 음성 파일은 미제작.

## AI 제작툴 복사용 인물 블록
아래 인물 블록 뒤에 실제 장면·행동·시선·카메라 지시를 붙인다. 이미지는 실제 참조 슬롯에도 첨부한다.

```text
CHARACTER_ID: FATHER
CHARACTER_VERSION: v01
WARDROBE_ID: FATHER-LOOK01
A fictional 41-year-old Korean father, 182cm, broad-shouldered naturally muscular build, square-oval face, warm dark brown eyes, substantial straight eyebrows, short black styled side-part hair with tapered sides, clean-shaven. Open hip-length dark olive field jacket, plain oatmeal crewneck knit, charcoal straight trousers, dark brown leather lace-up ankle boots. No hat, gloves, glasses, watch or jewelry. Preserve the attached FATHER reference identity and outfit.
STYLE: grounded photorealistic live-action cinema; natural anatomy, skin and fabric.
CONTINUITY: keep identity, age, hair, body proportions, garment design and colors. Change only shot-specified expression, pose, lighting and wetness.
REFERENCE_USE: attach FATHER_REF_v01.png as the actual character reference. This sheet shows ONE character in multiple views, not multiple people in the scene. A filename or URL in text is NOT an attached reference image.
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
