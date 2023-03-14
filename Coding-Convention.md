`omos-aos` 프로젝트는 아래와 같은 코딩 컨벤션을 따릅니다.
> 기본적으로 [안드로이드 Kotlin 스타일 가이드](https://developer.android.com/kotlin/style-guide?hl=ko)와 [Kotlin Coding convetion](https://kotlinlang.org/docs/coding-conventions.html) 공식 문서 가이드를 참고하였습니다.

# 1. File naming

## 1-1. Class files

모든 클래스 파일명은 파스칼 케이스로 작성됩니다. / ex: `MainActivity`, `FirstFragment`, `OmosDialog`

## 1-2. Resource files

모든 리소스 파일명은 스네이크 케이스로 작성됩니다. / ex: `activity_main`, `fragment_first`, `menu_bottom_nav`

### 1-2-1. Drawable files

- 메뉴, 버튼 등에 대한 아이콘은 `ic_이름` 으로 표현합니다. / ex: `ic_home`, `ic_omos_title`
- 사진과 같이 벡터로 표현하기 힘든 이미지는 `img_이름` 으로 표현합니다. / ex: `img_main_screen`

### 1-2-2. Layout files

- 레이아웃 파일명은 컴포넌트 이름을 시작으로한 스네이크 케이스로 작성됩니다.
- RecyclerView와 같은 리스트 형식 아이템 레이아웃은 `item_이름` 으로 작성됩니다.
- `include` 태그로 재사용할 수 있는 레이아웃은 `layout_이름` 으로 작성됩니다.

| Component        | Class Name             | Layout Name                   |
| ---------------- | ---------------------- | ----------------------------- |
| Activity         | `MainActivity`         | `activity_main.xml`           |
| Fragment         | `HomeFragment`         | `fragment_home.xml`           |
| Dialog           | `DoubleCheckDialog`    | `dialog_double_check.xml`     |
| AdapterView item | ---                    | `item_record.xml`             |
| Include layout   | ---                    | `layout_input.xml`            |

### 1-2-3. Menu files

모든 메뉴 파일명은 `menu_이름` 으로 작성됩니다. / ex: `menu_bottom_nav`, `menu_overflow`

### 1-2-4. Value files

모든 값 파일명은 복수형태의 단어로 작성됩니다. / ex: `strings.xml`, `styles.xml`, `themes.xml`, `colors.xml`, `dimens.xml`, `attrs.xml`