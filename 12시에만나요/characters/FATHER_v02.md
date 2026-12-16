# 아빠 — FATHER v02 / 원본 1·2화 기반

**현재 제작 기준: v02. 이전 임의 생성 가족 v01은 사용자 지시로 사용 제외.** 얼굴을 새로 생성하거나 복원하지 않고 원본 영상에서 추출했다.

## 실제 기준 이미지
![FATHER 원본 얼굴](FATHER_REF_v02.jpg)

![FATHER 반대 방향 참조](FATHER_SIDE_v02.jpg)

- [2화 가족 구도·의상](EP02_FAMILY_RIGHT_v02.jpg)
- [2화 반대 방향](EP02_FAMILY_LEFT_v02.jpg)
- [2화 부모 의상](EP02_PARENT_COSTUME_v02.jpg)
- [1화 집 장면](EP01_FAMILY_HOME_v02.jpg)
- [1화 넓은 구도·문신](EP01_FAMILY_WIDE_v02.jpg)
- [추출 시간과 좌표](source_frames_v02.json)

## 고정 얼굴·머리
원본 영상의 한국인 성인 남성 얼굴을 직접 따른다. 짧고 촘촘한 검은 머리, 넓고 다소 각진 얼굴과 묵직한 턱, 눈가·이마의 자연스러운 주름. 미화·회춘하거나 이전 v01의 모델 얼굴로 교체하지 않는다. 실제 나이·키·근육 수치는 미확정.

## 의상 ID — FATHER-EP02-LOOK01
2화의 낡은 질감이 있는 갈색 가죽 재킷과 짙은 버건디 계열 안쪽 상의를 기본으로 한다. 1화 집 장면의 겨자색 상의·갈색 재킷 조합은 별도 FATHER-EP01-HOME 변형이다. 올리브 필드 재킷·오트밀 니트는 제외한다. 안쪽 상의의 세부와 하의·신발은 장면 참조를 따르며 확인되지 않은 디자인을 확정하지 않는다.

## 역할과 효과
아들의 안내를 받아 귀신을 타격한다. 오른쪽 아래팔의 시계 문신과 붉은빛 타격이 1화에서 보인다. 보이지 않는 귀신의 위치를 혼자 알아내는 능력을 추가하지 않는다.

## AI 제작용 블록
```text
CHARACTER_ID: FATHER
ACTIVE_VERSION: v02
WARDROBE_ID: FATHER-EP02-LOOK01
FATHER v02: Match the actual adult Korean father in the attached EP02 reference crop, including short dense black hair, broad angular face, natural age lines and sturdy ordinary build. Worn brown leather jacket over dark burgundy inner top, as in EP02. No olive field jacket, oatmeal sweater, de-aging, model-face replacement or redesigned hairstyle. The EP01 home mustard inner top is a separate scene-specific look. Keep reference identity; the glowing clock on the forearm is an effect rather than a wristwatch.
Attach FATHER_REF_v02.jpg and FATHER_SIDE_v02.jpg as actual identity references. Use EP02_FAMILY_RIGHT_v02.jpg and EP02_PARENT_COSTUME_v02.jpg for garment context. Only include the people named in the requested shot; adjacent people in a source frame are not additional requested cast.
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
