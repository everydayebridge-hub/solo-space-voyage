# AI 제작 도구 전달용 — 12시에 만나요 / 현재 v02

**먼저 ACTIVE_CHARACTERS.json을 읽는다. 가족 3명은 원본 1·2화의 v02. 귀신 2종만 생성 v01을 유지한다. 이전 가족 스튜디오 시트와 v01 프롬프트는 사용하지 않는다. 저장소의 다른 작품 폴더나 루트 FEMALE_LEAD/GHOST를 가져오지 않는다.**

| ID | 정의 | 실제 첨부 이미지 |
|---|---|---|
| SON | [아들](SON.md) | [원본 얼굴](SON_REF_v02.jpg), [반대 방향](SON_SIDE_v02.jpg) |
| FATHER | [아빠](FATHER.md) | [원본 얼굴](FATHER_REF_v02.jpg), [반대 방향](FATHER_SIDE_v02.jpg) |
| MOTHER | [엄마](MOTHER.md) | [원본 얼굴](MOTHER_REF_v02.jpg), [반대 방향](MOTHER_SIDE_v02.jpg) |
| GHOST_WASHINGTON | [강의 귀신](GHOST_WASHINGTON.md) | [유지한 귀신](GHOST_WASHINGTON_REF_v01.png) |
| GHOST_PASTEUR | [검은 옷의 여자](GHOST_PASTEUR.md) | [유지한 귀신](GHOST_PASTEUR_REF_v01.png) |

[가족 의상·구도](EP02_FAMILY_RIGHT_v02.jpg), [부모 의상](EP02_PARENT_COSTUME_v02.jpg), [1화 집 의상](EP01_FAMILY_HOME_v02.jpg).

```text
PROJECT: 12시에 만나요
ACTIVE_MANIFEST: ACTIVE_CHARACTERS.json
FAMILY: SON v02, FATHER v02, MOTHER v02 — match the actual EP01/EP02 source-frame identities. Do not use the generated family v01.
GHOSTS: GHOST_WASHINGTON v01 or GHOST_PASTEUR v01 — retain the existing selected ghost designs unchanged.
STYLE: grounded Korean live-action supernatural family adventure. Warm amber practical light in the home; dark historical interiors with amber lamps and cool shadow detail; fear through stillness, reaction, gaze and offscreen threat. Preserve each scene's readable exposure, not crushed black faces.
SON wears a navy hoodie. FATHER wears the EP02 brown leather jacket and dark burgundy inner top. MOTHER has dark hair in a low ponytail with pale hair tie and wears a beige-taupe trench coat. Use each character's linked definition and actual reference images.
SON sees spirits and coaches position/timing; MOTHER blocks; FATHER strikes. The forearm clock glyph is not a wristwatch. Use EP01's blue SON, red FATHER and golden MOTHER motifs when effects are needed; do not turn EP02's inconsistent all-gold frames into new powers.
The source frames may contain adjacent family members, subtitles or background details. They are identity/context references only. Generate only the cast named in SHOT, with no copied subtitles, video titles or watermarks. Do not combine multiple frames into a different averaged face.
Use the images as actual reference inputs; a filename/URL in this text is not an attachment. These images are not automatically the new scene's first frame.
SHOT: [장소·인물 ID·의상·화면 좌우·시선 대상·행동 순서·카메라·마지막 자세]
```

실제 시작·중간·끝에서 얼굴·머리·옷·시선·손·문신 위치를 대조한다. URL 접근 또는 참조 슬롯 입력이 안 되면 그 사실을 알리고 기준 이미지를 직접 첨부할 수 있게 한다. 이번 정리는 특정 외부 생성 모델의 일관성 실험을 통과했다는 뜻이 아니다.

[원본 대조와 한계](SOURCE_REVIEW_v02.md) · [변경 이력](CHANGELOG.md)
