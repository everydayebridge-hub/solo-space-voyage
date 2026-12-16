# 사용 제외 — 이전 임의 생성 가족 v01

사용자 지시로 현재 제작에서 제외했다. 원문 개발 이력 보관용이며 아래 정의와 이미지로 새 장면을 만들지 않는다. 현재 기준은 ACTIVE_CHARACTERS.json의 v02다.

---

# 엄마 — MOTHER v01

「12시에 만나요」 전용 인물 기준. 제작 담당이 이번에 구체화한 v01이며 사용자 외형 확인 전이다. 실존 배우의 얼굴을 지정하지 않는다.

## 기준 이미지
![MOTHER 기준 시트](MOTHER_REF_v01.png)

- [4시점 기준 시트 다운로드](MOTHER_REF_v01.png)

## 고정 외형
- 인물 ID: `MOTHER` / 기준 버전: `v01`
- 나이: 38세 / 키: 168cm (제작 설계 수치이며 이미지로 실측한 값이 아님)
- 한국인 여성. 건강하고 날씬한 성인 체형, 타원형 얼굴, 부드럽게 드러나는 광대, 따뜻한 짙은 갈색 눈. 등 중간 길이의 긴 짙은 밤색 머리, 부드러운 옆가르마와 완만한 웨이브. 자연스러운 메이크업.

## 고정 의상 — MOTHER-LOOK01
앞을 열고 벨트를 매지 않은 무릎 길이 카멜 싱글 울 코트, 아이보리 크루넥 니트, 짙은 남색 일자 발목 길이 바지, 짙은 갈색 낮은 굽의 가죽 레이스업 앵클부츠, 작은 은색 스터드 귀걸이. 목걸이·가방·모자·시계 없음.

## 능력과 역할
귀신의 접근과 이동을 막는다. 귀신은 보지 못하며 아들의 안내에 맞춰 손과 몸의 위치를 바꿔 방어한다. 공격 능력을 추가하지 않는다.

## 연기·등장 연출
아들을 안정시키는 낮은 호흡과 집중된 눈빛. 힘을 쓸 때 손바닥·어깨·발의 버티는 압력을 보여준다. 늘 과장된 전투 포즈로 서 있지 않는다.

## 목소리 방향
한국어 모국어 성인 여성의 안정된 중저음. 다정하되 위험할 때 짧고 단호하게. 아직 고정 음성 파일은 미제작.

## AI 제작툴 복사용 인물 블록
아래 인물 블록 뒤에 실제 장면·행동·시선·카메라 지시를 붙인다. 이미지는 실제 참조 슬롯에도 첨부한다.

```text
CHARACTER_ID: MOTHER
CHARACTER_VERSION: v01
WARDROBE_ID: MOTHER-LOOK01
A fictional 38-year-old Korean mother, 168cm, healthy slender adult build, elegant oval face, warm dark brown almond eyes, long dark chestnut softly waved hair to mid-back with a soft side part. Open unbelted knee-length camel single-breasted wool coat, ivory high crewneck fine knit, dark navy straight ankle-length trousers, dark brown low-heel leather lace-up ankle boots, tiny silver stud earrings. Preserve the attached MOTHER reference face, hair, proportions and outfit. No hat, necklace, bag or watch.
STYLE: grounded photorealistic live-action cinema; natural anatomy, skin and fabric.
CONTINUITY: keep identity, age, hair, body proportions, garment design and colors. Change only shot-specified expression, pose, lighting and wetness.
REFERENCE_USE: attach MOTHER_REF_v01.png as the actual character reference. This sheet shows ONE character in multiple views, not multiple people in the scene. A filename or URL in text is NOT an attached reference image.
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
