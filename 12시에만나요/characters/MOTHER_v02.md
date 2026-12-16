# 엄마 — MOTHER v02 / 원본 1·2화 기반

**현재 제작 기준: v02. 이전 임의 생성 가족 v01은 사용자 지시로 사용 제외.** 얼굴을 새로 생성하거나 복원하지 않고 원본 영상에서 추출했다.

## 실제 기준 이미지
![MOTHER 원본 얼굴](MOTHER_REF_v02.jpg)

![MOTHER 반대 방향 참조](MOTHER_SIDE_v02.jpg)

- [2화 가족 구도·의상](EP02_FAMILY_RIGHT_v02.jpg)
- [2화 반대 방향](EP02_FAMILY_LEFT_v02.jpg)
- [2화 부모 의상](EP02_PARENT_COSTUME_v02.jpg)
- [1화 집 장면](EP01_FAMILY_HOME_v02.jpg)
- [1화 넓은 구도·문신](EP01_FAMILY_WIDE_v02.jpg)
- [추출 시간과 좌표](source_frames_v02.json)

## 고정 얼굴·머리
원본 영상의 한국인 성인 여성 얼굴을 직접 따른다. 검은 머리 또는 매우 짙은 갈색 머리를 옆가르마로 정리해 낮은 포니테일로 묶는다. 밝은 베이지·연분홍 계열의 머리끈이 보인다. 실내의 긴장된 자연스러운 얼굴과 성인 나이감을 유지한다. 느슨하게 푼 긴 웨이브나 새 모델 얼굴로 대체하지 않는다. 실제 나이·키는 미확정.

## 의상 ID — MOTHER-EP02-LOOK01
베이지·토프 계열 트렌치코트. 어깨 견장, 넓은 라펠, 어두운 단추, 소매 탭과 허리벨트가 보인다. 2화는 안쪽에 회베이지 계열의 단정한 상의가 보이며, 1화 집 장면에서는 밝은 니트와 작은 목걸이가 관찰된다. 1화 집의 안쪽 옷은 MOTHER-EP01-HOME으로 구분한다. v01 카멜 싱글 울 코트·푸른 바지·부츠·은색 귀걸이 조합은 기준에서 제외한다.

## 역할과 효과
아들의 안내에 맞춰 귀신을 막는다. 1화에서 아래팔 문신과 손 앞의 황금색 원형 결계가 보인다. 아빠처럼 타격하는 능력을 추가하지 않는다.

## AI 제작용 블록
```text
CHARACTER_ID: MOTHER
ACTIVE_VERSION: v02
WARDROBE_ID: MOTHER-EP02-LOOK01
MOTHER v02: Match the actual Korean mother in the attached EP02 frame crop. Natural adult face, dark side-parted hair gathered into a LOW PONYTAIL with a pale beige/pink hair tie. Beige-taupe trench coat with shoulder epaulettes, wide lapels, dark buttons, cuff tabs and belt; a subdued gray-beige inner top as visible in the EP02 costume frame. No loose chestnut waves, camel single-breasted wool coat, glamor makeover or previous generated MOTHER v01 face. Preserve the source appearance. Her blocking effect is the golden circular clock-like barrier shown in EP01.
Attach MOTHER_REF_v02.jpg and MOTHER_SIDE_v02.jpg as actual identity references. Use EP02_FAMILY_RIGHT_v02.jpg and EP02_PARENT_COSTUME_v02.jpg for garment context. Only include the people named in the requested shot; adjacent people in a source frame are not additional requested cast.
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
