# 아들 — SON v02 / 원본 1·2화 기반

**현재 제작 기준: v02. 이전 임의 생성 가족 v01은 사용자 지시로 사용 제외.** 얼굴을 새로 생성하거나 복원하지 않고 원본 영상에서 추출했다.

## 실제 기준 이미지
![SON 원본 얼굴](SON_REF_v02.jpg)

![SON 반대 방향 참조](SON_SIDE_v02.jpg)

- [2화 가족 구도·의상](EP02_FAMILY_RIGHT_v02.jpg)
- [2화 반대 방향](EP02_FAMILY_LEFT_v02.jpg)
- [2화 부모 의상](EP02_PARENT_COSTUME_v02.jpg)
- [1화 집 장면](EP01_FAMILY_HOME_v02.jpg)
- [1화 넓은 구도·문신](EP01_FAMILY_WIDE_v02.jpg)
- [추출 시간과 좌표](source_frames_v02.json)

## 고정 얼굴·머리
원본 영상의 한국인 남자아이 얼굴을 직접 따른다. 검은 짧은 머리, 이마를 덮는 둥근 앞머리, 어린이의 부드러운 볼과 작은 턱. 실제 나이와 키는 원본 자료에서 확인되지 않아 수치로 확정하지 않는다.

## 의상 ID — SON-EP02-LOOK01
짙은 남색 후드 상의. 노란 후드·퀼팅 조끼·버건디 손목시계는 사용하지 않는다. 원본의 작은 가슴 표식은 보이나 브랜드로 단정하거나 새 로고를 만들지 않는다. 하의·신발의 세부는 선명한 기준이 부족해 미확정.

## 역할과 효과
귀신을 보고 부모에게 방향·타이밍을 알려준다. 오른쪽 아래팔의 시계 문신과 푸른빛은 1화의 핵심 시각 모티프다. 기계식 손목시계로 바꾸지 않는다.

## AI 제작용 블록
```text
CHARACTER_ID: SON
ACTIVE_VERSION: v02
WARDROBE_ID: SON-EP02-LOOK01
SON v02: Use the actual boy in the attached EP02 source-frame crop as the facial identity. Short straight black hair with rounded fringe, natural child face and proportions. Dark navy hoodie, no yellow hoodie, no quilted vest and no wristwatch. Preserve original face and age appearance; do not substitute the previous generated SON v01. The forearm clock mark is an effect, not a watch. Do not infer unseen footwear or exact height.
Attach SON_REF_v02.jpg and SON_SIDE_v02.jpg as actual identity references. Use EP02_FAMILY_RIGHT_v02.jpg and EP02_PARENT_COSTUME_v02.jpg for garment context. Only include the people named in the requested shot; adjacent people in a source frame are not additional requested cast.
Preserve source identity, natural skin and grounded live-action lighting. Do not reproduce source subtitles, logos, the old pose, background or clock-effect errors. Change only shot-specific action, gaze, camera, lighting and expression.
SHOT: [장소·좌우 배치·시선 대상·행동 순서·카메라·마지막 자세]
```

## 원본 근거와 한계
- [1화 라이트 형제](https://www.youtube.com/watch?v=g1JBlNxxYFs), 게시일 2026-12-15.
- [2화 에디슨](https://www.youtube.com/watch?v=adOKIt-4TTk), 게시일 2026-12-16.
- 두 원본은 720×1280. 인물 JPG는 원본 크롭이며 업스케일·얼굴 보정·재생성 없음.
- 이 자료는 4시점 스튜디오 시트가 아니다. 완전한 정면·후면·신발 기준은 미확보. 없는 각도를 확인했다고 주장하지 않는다.
- 원본의 컷별 얼굴·안쪽 옷 차이를 평균내 새로운 얼굴로 합성하지 않는다. 이 v02의 주 기준은 2화, 1화는 보조·집 의상 기준이다.
- 음성 트랙은 있지만 이번 검토는 영상 프레임·화면 자막·채널 설명 기준이다. 소리를 직접 들었다거나 목소리 검수를 마쳤다고 하지 않는다.

[전체 현재 기준](ACTIVE_CHARACTERS.json) · [변경 기록](CHANGELOG.md)
