# AI 제작 도구 전달용 — 12시에 만나요 v01

이 문서는 장면을 만들기 전에 읽는 인물 기준이다. 시트 이미지는 텍스트에 주소를 적는 것만으로 첨부되지 않는다. 이미지 입력을 지원하는 실제 참조 슬롯에 넣어야 한다.

| 인물 ID | 정의 | 실제 첨부 파일 |
|---|---|---|
| SON | [아들](SON.md) | [SON_REF_v01.png](SON_REF_v01.png) |
| FATHER | [아빠](FATHER.md) | [FATHER_REF_v01.png](FATHER_REF_v01.png) |
| MOTHER | [엄마](MOTHER.md) | [MOTHER_REF_v01.png](MOTHER_REF_v01.png) |
| GHOST_WASHINGTON | [워싱턴 편 강의 귀신](GHOST_WASHINGTON.md) | [GHOST_WASHINGTON_REF_v01.png](GHOST_WASHINGTON_REF_v01.png) |
| GHOST_PASTEUR | [파스퇴르 편 검은 옷의 여자](GHOST_PASTEUR.md) | [GHOST_PASTEUR_REF_v01.png](GHOST_PASTEUR_REF_v01.png) |

## 공통 지시 블록
```text
PROJECT: 12시에 만나요
CANONICAL_REFERENCE_VERSION: v01
STYLE: grounded photorealistic live-action supernatural cinema.
Use the character IDs and wardrobe IDs in the linked individual definitions. Match the actually attached reference images. Each sheet shows multiple views of ONE person, not multiple characters.
Do not redesign faces, age, hair, body proportions or clothing. Preserve clothing colors and accessories. Do not borrow assets or characters from other projects in this repository.
SON alone sees spirits and guides location and timing. MOTHER blocks spirits but cannot see them. FATHER strikes spirits but cannot see them. Do not give them new powers.
A character sheet is an identity reference, NOT the scene's first frame. Create a single coherent scene composition from it before image-to-video generation.
Only include the characters named in SHOT. Do not reproduce the studio backdrop, sheet panels or labels in the actual scene.
SHOT: [장소, 등장 인물 ID, 의상 ID, 화면 좌우, 바라보는 대상, 동작 순서, 카메라 움직임, 마지막 자세]
```

## 예시 — 엄마가 창밖을 바라보는 별도 장면
다음은 사용법 예시이며 역사 시나리오의 새 설정으로 확정하지 않는다.
```text
CHARACTERS: MOTHER v01 / MOTHER-LOOK01; GHOST_PASTEUR v01 / GP-LOOK01.
Actual attachments: MOTHER_REF_v01.png, GHOST_PASTEUR_REF_v01.png.
One cinematic 9:16 shot inside a dim room. MOTHER stands on screen left and GHOST_PASTEUR stands on screen right, both turned three-quarter away from camera toward the same large window. MOTHER's long dark chestnut hair, camel coat and ivory knit match her reference. The apparition retains its black high-collar dress and low bun; if its face becomes visible, it has only a mouth and no eyes or nose. Both look outside at a star field, not at the lens. Begin still, then MOTHER slowly turns her head a few degrees toward the apparition while keeping her body at the window. Camera fixed. No extra characters, sheet panels, text or wardrobe changes.
```

## 파일 접근 제한
- GitHub 정의 주소는 사람이 읽는 페이지다. 외부 도구가 링크를 열지 못하면 인물 블록을 복사하고 이미지를 다운로드해 직접 첨부한다.
- GitHub 이미지 페이지에서 이미지를 다운로드할 수 있다. 원시 파일 주소는 해당 파일의 Raw 또는 Download에서 확인한다.
- 제작 시 GitHub Copy permalink 또는 y 키로 커밋에 고정한다. main 주소의 이후 변경과 혼동하지 않는다.
- 모델별 참조 이미지 개수·해상도 지원은 이번 작업에서 시험하지 않았다. 이 패키지 자체가 특정 도구에서 일관성을 보장했다는 뜻은 아니다.
