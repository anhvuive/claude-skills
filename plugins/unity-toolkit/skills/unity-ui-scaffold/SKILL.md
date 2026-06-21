---
name: unity-ui-scaffold
description: Scaffold Unity mobile UI (Menu, Popup, Item lap lai) thanh prefab + view code. Dung khi tao moi, gen, hoac refactor bat ky UI nao trong Unity, va khi review code UI ve cac van de runtime UI-gen, UnityEvent Inspector, event leak, closure-in-loop, business logic trong view. Ap dung uGUI va UI Toolkit, toi uu cho mobile.
---

# AI UI Generation Rules (Unity / Mobile)

> Mục tiêu: khi dùng AI gen UI, output luôn ở dạng **prefab + view/binding code**, không bao giờ dựng UI bằng code lúc runtime cho UI tĩnh. Tránh các vấn đề: rebuild cost, responsive vỡ, refactor không safe, git bẩn, event leak, closure bug.
>
> Cách dùng: `@import` file này vào CLAUDE.md của project, hoặc đính kèm vào prompt khi yêu cầu AI gen UI.

---

## 0. Nguyên tắc cốt lõi (đọc trước khi làm bất cứ gì)

1. **Visual sống trong prefab, không sống trong C#.** Menu, Popup, Item lặp lại → prefab. Layout/anchor/size/màu định nghĩa trong prefab, KHÔNG hardcode trong code.
2. **AI gen = prefab structure + view code + binding logic.** KHÔNG gen code tự `new GameObject()` / `AddComponent` để dựng UI tĩnh lúc runtime.
3. **View "ngu", logic ở presenter.** View chỉ làm 2 việc: forward event lên trên + update visual. Business logic KHÔNG nằm trong view.
4. **Event đăng ký trong code, không qua UnityEvent Inspector.**
5. **Reference qua `[SerializeField]`, gán trong Inspector.** Không `GetComponent`/`Find` runtime để lấy ref UI.

---

## 1. Output format

### PHẢI
- Menu / Popup / Item lặp lại → **prefab**.
- Mỗi prefab có 1 MonoBehaviour "View" (`XxxView` / `XxxPopup` / `XxxItemView`).
- UI động (list, grid procedural) → **prefab template + code populate data** (data binding), không dựng từng element from scratch.

### KHÔNG
- ❌ Dựng nguyên hierarchy UI bằng C# lúc runtime cho UI tĩnh.
- ❌ Hardcode position/size/padding/color trong code (magic numbers).
- ❌ Trộn nhiều element vào 1 script khổng lồ tự build tất cả.

### Ngoại lệ chấp nhận code-gen
- Debug tool, editor tool, runtime-defined structure không biết trước. Production UI thì không.

---

## 2. Cấu trúc View class

- 1 View MonoBehaviour cho mỗi Menu/Popup/Item.
- Reference UI element qua `[SerializeField]`, gán Inspector → nhanh, không lookup runtime.
- View chỉ: (a) forward event, (b) update visual qua method `Bind()/Refresh()`.
- Logic (điều kiện, tính toán, gọi service) → đẩy ra Presenter/Controller.

```csharp
// View "ngu" — chỉ forward + update visual
public class MainMenuView : UIView
{
    [SerializeField] Button playButton;
    [SerializeField] Button settingsButton;
    [SerializeField] TMP_Text coinText;

    public event Action PlayClicked;
    public event Action SettingsClicked;

    protected override void Subscribe()
    {
        playButton.onClick.AddListener(() => PlayClicked?.Invoke());
        settingsButton.onClick.AddListener(() => SettingsClicked?.Invoke());
    }
    protected override void Unsubscribe()
    {
        playButton.onClick.RemoveAllListeners();
        settingsButton.onClick.RemoveAllListeners();
    }

    public void SetCoins(int value) => coinText.text = value.ToString();
}
```

---

## 3. Event registration — trong code, KHÔNG qua Inspector

### PHẢI
- `button.onClick.AddListener(...)` trong code.

### KHÔNG
- ❌ Kéo thả vào onClick() persistent listener trên Inspector.

**Lý do:** UnityEvent Inspector compiler không thấy → rename/xóa method là vỡ âm thầm runtime, không Find Usages được, không refactor được, và bị chôn trong YAML prefab/scene → git khó review, dễ conflict.

---

## 4. Lifecycle — kỷ luật subscribe / unsubscribe

| Loại object | Subscribe | Unsubscribe |
|---|---|---|
| Menu / Popup (sống lâu) | `Awake` | `OnDestroy` |
| Item POOLED (reuse) | `Awake` (1 lần), handler đọc data hiện tại | `OnDestroy` / `RemoveAllListeners` |

### KHÔNG
- ❌ `AddListener` trong `OnEnable` mà thiếu `RemoveListener` trong `OnDisable` → duplicate subscription mỗi lần bật lại / lấy từ pool.
- ❌ Subscribe lại mỗi lần item được tái dùng từ pool.

**Quy tắc vàng cho pooled item:** subscribe ĐÚNG 1 LẦN ở `Awake`, handler luôn đọc `Data` đang bind hiện tại (không capture data lúc subscribe).

---

## 5. Item lặp lại — KHÔNG closure-in-loop

### KHÔNG (bug + allocation)
```csharp
for (int i = 0; i < items.Count; i++)
    items[i].button.onClick.AddListener(() => OnClick(i)); // ❌ tất cả trỏ index cuối
```

### PHẢI — mỗi item tự bắn event lên parent kèm `this`/`Data`
```csharp
public class ItemView : MonoBehaviour
{
    [SerializeField] Button button;
    [SerializeField] TMP_Text label;

    public event Action<ItemView> Clicked;
    public ItemData Data { get; private set; }

    void Awake()     => button.onClick.AddListener(() => Clicked?.Invoke(this));
    void OnDestroy() => button.onClick.RemoveAllListeners();

    public void Bind(ItemData data)
    {
        Data = data;
        label.text = data.Name;
    }
}

// Parent / list controller
itemView.Clicked += OnItemClicked;
void OnItemClicked(ItemView v) => HandleSelect(v.Data); // biết item nào qua Data
```

---

## 6. Reference safety

- Thêm guard để không NullReference âm thầm khi quên gán `[SerializeField]`.

```csharp
void OnValidate()
{
    if (!button) button = GetComponentInChildren<Button>(); // auto-grab khi thiếu
}
// hoặc trong Awake: Debug.Assert(button, $"{name}: missing button ref");
```

---

## 7. Pooling cho item lặp lại

- List/grid item → **object pool**, KHÔNG `Instantiate`/`Destroy` liên tục.
- Khi trả về pool: reset state, KHÔNG cần re-subscribe (đã subscribe ở Awake).
- Khi lấy ra: gọi `Bind(data)` để cập nhật nội dung.

---

## 8. Responsive / anchoring

- Anchor + RectTransform set trong **prefab**, không tính position bằng code.
- Test trên nhiều aspect ratio (mobile) — layout phải do anchor/LayoutGroup lo, không phải số hardcode.
- Cẩn thận chi phí `LayoutGroup` rebuild: với list lớn cân nhắc tự layout hoặc disable layout group sau khi build.

---

## 9. Separation of concerns (MVP)

```
[Prefab] ── visual
   │
[View] ── [SerializeField] refs, forward event, update visual (NGU)
   │  event ↑   /   method call ↓ (Bind/Refresh)
[Presenter/Controller] ── business logic, gọi service (SaveService, AdsService...)
   │
[Model/Data] ── ScriptableObject / data class
```

- View KHÔNG biết service, KHÔNG chứa logic.
- Presenter cầm View, subscribe event của View, gọi `view.Bind(...)`.

---

## 10. Base class tái dùng

```csharp
// Base cho mọi view: tự lo lifecycle subscribe/unsubscribe
public abstract class UIView : MonoBehaviour
{
    protected virtual void Awake()     => Subscribe();
    protected virtual void OnDestroy() => Unsubscribe();

    protected abstract void Subscribe();
    protected abstract void Unsubscribe();
}
```

```csharp
// Base cho popup: show/hide chuẩn
public abstract class UIPopup : UIView
{
    [SerializeField] protected CanvasGroup canvasGroup;

    public virtual void Show()
    {
        gameObject.SetActive(true);
        SetInteractable(true);
    }

    public virtual void Hide()
    {
        SetInteractable(false);
        gameObject.SetActive(false);
    }

    protected void SetInteractable(bool on)
    {
        if (!canvasGroup) return;
        canvasGroup.interactable = on;
        canvasGroup.blocksRaycasts = on;
    }
}
```

---

## CHECKLIST — AI phải tự kiểm trước khi xuất code UI

- [ ] Visual ở prefab, KHÔNG dựng UI bằng code runtime cho UI tĩnh?
- [ ] Reference qua `[SerializeField]`, KHÔNG `GetComponent`/`Find` runtime?
- [ ] Event đăng ký trong code, KHÔNG UnityEvent Inspector?
- [ ] Có subscribe ở `Awake` và unsubscribe ở `OnDestroy`?
- [ ] Item lặp lại: mỗi item tự bắn event qua `this`/`Data`, KHÔNG closure-in-loop?
- [ ] Item dùng pool, KHÔNG Instantiate/Destroy liên tục?
- [ ] View KHÔNG chứa business logic (đẩy ra presenter)?
- [ ] KHÔNG magic number position/size/color trong code?
- [ ] Có `OnValidate`/assert chống null reference?
- [ ] Responsive bằng anchor/LayoutGroup, KHÔNG hardcode position?

---

## Prompt template (paste khi nhờ AI gen UI)

```
Gen UI <tên màn/popup> cho Unity mobile theo rule sau:
- Visual để mình tự dựng prefab (hoặc gen prefab structure), KHÔNG dựng UI bằng code runtime.
- Tạo class View kế thừa UIView/UIPopup: reference qua [SerializeField], event đăng ký
  trong code (Subscribe/Unsubscribe), KHÔNG dùng UnityEvent Inspector.
- View chỉ forward event (C# event) + update visual qua Bind()/Refresh(), KHÔNG chứa logic.
- Item lặp lại: class ItemView riêng, tự bắn event Clicked<ItemView> lên parent, subscribe
  1 lần ở Awake, dùng object pool.
- Logic đặt ở Presenter riêng, không nằm trong View.
- Tuân thủ checklist trong unity-ui-scaffold.
```
