# Issue 1. 스팬이 많을 때 텍스트 수정시 버벅이는 Issue

## 발생한 문제

많은 양의 텍스트가 생겨, 드롭캡을 위한 span의 개수가 많아지면 텍스트를 수정할 때 버벅이는 현상이 발생했습니다. 기기 메모리 상태에 따라 텍스트 양에 따라 버벅이는 편차가 컸으며, 최악의 경우 3828개의 글자가 있을때 전체 텍스트를 지우는 데 20초 이상 걸렸습니다.


문제 화면

![1-1](https://user-images.githubusercontent.com/7623664/132101407-f25d63a8-65ff-4a20-974e-47bcbd7beb3a.gif)


**최종 결과** : 위와 같은 양의 텍스트가 있을 때 전체 텍스트를 지우는 데 평균적으로 1.3초 정도 소요되며, 다른 텍스트 수정도 훨씬 빨라지게 되었습니다.

![1-2](https://user-images.githubusercontent.com/7623664/132101421-3b942aed-466e-439e-8392-cfdd0e27219b.gif)


## 해결과정

### 1. 드롭캡 인덱스 계산을 다른 스레드에서 진행

시도 이유 : 텍스트가 수정될 때마다 수행하는 인덱스 계산 로직에 문제가 있을지 모른다는 생각에 시도했습니다. 

메인 UI스레드가 아니라 코루틴을 이용해 Default 디스패쳐에서 수행되도록 처리, 인덱스 계산이 끝나면 다시 Main스레드에서 `setSpan()`, `removeSpan()`이 되도록 했습니다.

```kotlin
override fun afterTextChanged(s: Editable?) {
    reflow()
}

private fun reflow() = launch {
    val reflowTask = async(Dispatchers.Default) {
        text?.let {
            return@async dropCapManager.reflowDropCap(
                startWatcher,
                beforeWatcher,
                countWatcher,
                it.toString()
            )
        }

    }
    val remove = reflowTask.await()
    setDropCap(remove)
}

private fun setDropCap(removeDropCaps: ArrayList<DropCapData>?) {
    removeDropCaps?.forEach {
        removeDropCap(it)
    }
    setDropCapView()
}
```

결과 : 아무런 효과가 없었습니다. 오히려 더 느려질때도 있었는데 이는 스레드 전환에서 추가적인 오버헤드가 발생해 그런 것이라 생각했습니다.

느낀점 : 문제의 근원이 인덱스 계산 로직이 아니라 다른 곳에 있다고 생각하게 되었습니다.

### 2. 텍스트 수정과 Span 변경에 타이밍을 주었습니다.

시도 이유 : 텍스트를 모두 선택해 한꺼번에 지울때 `PopupWindow`가 버벅였고, 실제 지워지는 동안 로그를 보면 `beforeTextChanged()`와 `onTextChanged()` 사이에서 `PopupWindow`와 관련된 로그가 굉장히 많이 나왔습니다.

<img width="640" alt="1-3" src="https://user-images.githubusercontent.com/7623664/132101435-16332d07-dd3c-4eaa-89e5-4ed458723aa4.png">


`Handler.postDelayed()`를 이용해 `afterTextChanged()`에서 잠깐의 타이밍 후에 `setSpan()`, `removeSpan()`이 되도록 했습니다.

```kotlin
private val dropCapHandler = Handler(Looper.getMainLooper())

override fun afterTextChanged(s: Editable?) {
    val removeDropCaps = dropCapManager.reflowDropCap(
        startWatcher,
        beforeWatcher,
        countWatcher,
        s.toString()
    )
    dropCapHandler.postDelayed(delayInMillis = 50L) {
        setDropCap(removeDropCaps)
    }
}

private fun setDropCap(removeDropCaps: ArrayList<DropCapData>?) {
    removeDropCaps?.forEach {
        removeDropCap(it)
    }
    setDropCapView()
}
```

결과 : 아무런 효과가 없었으며, 텍스트가 수정될때 마다 스팬이 delay되었다가 입혀지기 때문에 깜빡이는 것처럼 보여 ui가 더 엉망이 되는 현상까지 발생했습니다.

### 3. 드롭캡 인덱스 조정 로직 분리

`beforeTextChanged()`, `onTextChanged()`, `afterTextChanged()` 사이에 많은 시간이 걸리는데, `onTextChanged()`에서 인덱스 조정 로직을 모두 수행해 생기는 부담을 줄이고 싶었습니다. 로직을 분리해 지워지는 텍스트 부분의 인덱스 처리는 `beforeTextChanged()`에서, 추가되는 부분은 `onTextChanged()`에서 수행하도록 처리했습니다.

```kotlin
override fun beforeTextChanged(s: CharSequence?, start: Int, count: Int, after: Int) {
    // 지워지는 부분 처리 및 수정되는 만큼 인덱스 조정
    s?.let {
        dropCapManager.processDeleteText(
            startTextIdx = start,
            endTextIdx = start + count,
            move = after - count
        ).forEach {
            // 지워지는 드롭캡 삭제
            // afterTextChanged()에서 setSpan(), removeSpan()까지 하는 부담을 줄이기 위해 임시 방안
            removeDropCap(it)
        }
    }
}

override fun onTextChanged(s: CharSequence?, start: Int, before: Int, count: Int) {
    s?.let {
        //추가되는 문자중 엔터 포함한게 있을 경우 새로 추가
        dropCapManager.processInsertText(
            startTextIdx = start,
            endTextIdx = start + count,
            newTextSequence = it
        )
    }
}
override fun afterTextChanged(s: Editable?) {
    //텍스트를 드래그로 옮길 경우 스팬이 복사 되는 것 방지
    if (insertCount > 1 && !isPasteAction)
        removeSpanBeforeInsert(insertStart, insertCount)
    //모든 드롭캡 setSpan()
    setDropCapAllPosition()
}
```

결과 : 큰 차이가 없었습니다.

느낀점 : 결과적으로는 큰 차이가 없지만, 기존에 하나의 함수에서 삭제와 추가에 대한 모든 드롭캡 처리를 하는 것은 유지보수 측면에서 좋지 않다고 생각해 이후부터 수행하는 기능 단위로 함수를 분리했습니다.

### 4. 스팬의 개수 줄이기-1

<img width="400" alt="1-4" src="https://user-images.githubusercontent.com/7623664/132101449-5b049763-b47a-4e95-9cbc-9baca485ac2e.png">

Profiler를 통해 스팬을 지우는데 많은 시간이 소모되고 있는 걸 알았습니다.

<img width="800" alt="1-5" src="https://user-images.githubusercontent.com/7623664/132101461-3483dc1a-7fff-47f6-9261-ec57b90996bc.png">

특히 기본 스팬은 최대 8개, 드롭캡을 위한 스팬이 5개가 있어, 한글자에 최대 13개의 스팬이 입혀지는 문제가 있었습니다. 또한 텍스트를 다시 그리도록 하는 `TextView`에 `spanChange()`주석에 보면 이 작업이 오래 걸린다고 적혀 있었고, 성능을 좋게 하기 위해 스팬의 개수를 줄이는 데 집중했습니다. 

그중 첫번째 시도로 기존에는 문단이 새로 만들어지면 바로 span을 적용했는데, 아무 글자가 없는 문단이더라도 Span을 적용했고, 문단에 아무 글자가 없을때는 `setSpan()`을 하지 않도록 처리했습니다.

```kotlin
private fun setDropCapAtPosition(dropCapIdx: Int) {
    if (checkRange(dropCapIdx) && isNotEmptyDropCapLetter(dropCapIdx)) {
        dropCapManager.dropCapDataMap[dropCapIdx]?.let { values ->
            values.whats.values.forEach {
                setSpanByInstance(dropCapIdx, values.flags, it)
            }
        }
    }
}

//드롭캡 인덱스 자리에 엔터가 있다면 빈 문단입니다.
private fun isNotEmptyDropCapLetter(dropCapIdx: Int): Boolean {
    val toStringText = text.toString()
    return (dropCapIdx < toStringText.length && toStringText[dropCapIdx] != '\n')
}

private fun checkRange(start: Int) = start in (0 until length())

private fun setDropCapAllPosition() {
    val spannable = text as? Spannable ?: return
    if (spannable.isNotEmpty()) {
        for (dropCapIdx in dropCapManager.dropCapPositions) {
            setDropCapAtPosition(dropCapIdx)
        }
    }
}
```

결과 : 비어있는 문단이 많을 경우 성능이 조금 더 좋아졌습니다.

느낀점 : 비어있는 문단이 많을 때 성능이 좋아진 것을 보고, 스팬의 개수를 줄이는 데 집중하게 되었습니다.

### 5. 스팬의 개수 줄이기-2

<img width="700" alt="1-6" src="https://user-images.githubusercontent.com/7623664/132101481-81db6816-f59c-4f74-8ee3-f811f6186a5d.png">

드롭캡에 적용하는 스팬은 모두 하나의 글자 단위에 입히는 스팬이었고, `MetricAffectingSpan`을 custom하게 모든 드롭캡 스타일이 적용되는 span을 만들었습니다.

`CharacterStyle`도 상속받을 수 있지만, `MetricAffectingSpan`을 상속 받은 이유는 바로 텍스트 크기도 함께 변할 수 있기 때문인데, `CharacterStyle`의 경우 `updateDrawState()`만 구현하지만, `MetricAffectingSpan`은 `updateMeasureState()`도 함께 구현해야 합니다. 특히 `TextLine`클래스에서 text가 그려지는 한 줄의 스타일을 나타내기 위한 역할을 하는데, 여기서 `MetricAffectingSpan`의 `updateMeasureState()`를 트리거 시키면서 해당 줄에 있는 다른 글자에도 영향을 미치게 됩니다.
이처럼 크기와 글자 폰트처럼 텍스트 라인에 있는 다른 글자에도 영향을 미칠 수 있기 때문에 `MetricAffectingSpan`을 상속받아 구현했습니다.


```kotlin
class DropCapSpan : MetricAffectingSpan() {
    @Px
    var textSize: Float = 0.0f
    var isBold: Boolean = false
    var isItalic: Boolean = false
    var isUnderline: Boolean = false

    @ColorInt
    var textColor: Int = 0
    var typeface: Typeface? = null
    var letterSpace = 0.0f
    
    //중략...
}
```

결과 : 텍스트마다 생기는 기본 스팬을 포함해 기존 최대 13개의 스팬이 한글자에 있었지만, 9개로 스팬의 개수가 확 줄었습니다. 한꺼번에 텍스트를 지우는데 6배 가량 시간이 줄었을 정도로 성능이 많이 개선되었습니다. 아래는 자세한 시간차이 비교입니다.

![1-7](https://user-images.githubusercontent.com/7623664/132101492-6cfadc00-e7a7-4d4d-b75e-768111c5c00f.png)

**이를 만들면서 구현하려고 했던 점**

1. 기존의 immutable한 기본 스팬을 mutable한 스팬으로 만들려고 했습니다. 더이상 동적으로 스타일을 바꿀때 스팬을 지우고, 새로 만들지 않아도 되었습니다. 덕분에 내부적으로 스팬을 지우고, 추가하면서 텍스트를 다시 그리는 처리를 안해도 되었습니다. 특히 폰트가 입혀져 있을때 볼드나 이탤릭을 변경하게 되면 `StyleSpan`뿐만 아니라 `CustomTypefaceSpan`도 새로 변경해야 했는데, 이를 한번에 처리할 수 있었습니다.

- 기존의 볼드 스타일을 수정할때 처리 로직

```kotlin
//typeface가 적용되었으면 typeface 스타일도 바꿔줍니다.
fun toggleBoldSelectedDropCap() {
    if (!isCorrectSelection()) return

    val dropCapIdx = min(selectionStart, selectionEnd)
    val key = DropCapStyleKey.BOLD

    when (hasSpanInDropCapIdx(key, dropCapIdx)) {
        true -> removeSpanAlsoMap(key, dropCapIdx)
        false -> createSpanAlsoMap(key, dropCapIdx, createBoldSpan())
    }

    changeTypefaceStyleIfExist(dropCapIdx)
}

private fun removeSpanAlsoMap(key: DropCapStyleKey, dropCapIdx: Int) {
    dropCapManager.dropCapDataMap[dropCapIdx]?.let { data ->
        data.whats.remove(key)?.let {
            removeSpanByInstance(it)
        }
    }
}

private fun createSpanAlsoMap(key: DropCapStyleKey, dropCapIdx: Int, span: Any) {
    dropCapManager.dropCapDataMap[dropCapIdx]?.let { data ->
        if (!data.whats.containsKey(key)) {
            data.whats[key] = span
            setSpanByInstance(dropCapIdx, data.flags, span)
        }
    }
}

private fun changeTypefaceStyleIfExist(dropCapIdx: Int) {
    if (!hasSpanInDropCapIdx(DropCapStyleKey.TYPEFACE, dropCapIdx)) return

    dropCapManager.dropCapDataMap[dropCapIdx]?.let {
        val isBold = hasSpanInDropCapIdx(DropCapStyleKey.BOLD, dropCapIdx)
        val isItalic = hasSpanInDropCapIdx(DropCapStyleKey.ITALIC, dropCapIdx)

        (it.whats[DropCapStyleKey.TYPEFACE] as CustomTypeFaceSpan).apply {
            typefaceStyle = getTypefaceStyle(isBold, isItalic)
        }
    }
}

private fun getTypefaceStyle(
    isBold: Boolean = isDefaultDropCapBold,
    isItalic: Boolean = isDefaultDropCapItalic
): Int {
    Log.d("getTypefaceStyle : ", "bold : $isBold, italic : $isItalic")
    return if (isBold && isItalic) {
        Typeface.BOLD_ITALIC
    } else if (isBold) {
        Typeface.BOLD
    } else if (isItalic) {
        Typeface.ITALIC
    } else {
        Typeface.NORMAL
    }
}
```

- 새롭게 변경된 볼드 스타일 변경 처리 로직

```kotlin
//볼드만 바꾸면 DropCapSpan내에서 바뀐 스타일대로 폰트에 적용됩니다.
fun toggleBoldSelectedDropCap() {
    if (!isCorrectSelection()) return

    val dropCapIdx = min(selectionStart, selectionEnd)
    dropCapManager.dropCapDataMap[dropCapIdx]?.let {
        it.what.isBold = !it.what.isBold
        setSpanByInstance(dropCapIdx, it.flags, it.what)
    }
}
```

2. `ParcelableSpan`은 구현하지 말고, `Parcelable`을 구현하자

외부에서 텍스트를 붙여넣기 하는 것은 붙여넣기 될 때 `ClipBoardManager`에서 받은 텍스트의 span을 없애 붙여넣기하도록 해서 해결할 수 있었습니다. 하지만 에디터 내에서 selection한 텍스트를 드래그해서 옮기는 것은 이 방법으로 해결할 수 없었고, 따라서 기존에는 텍스트가 새로 입력할 때마다 내가 만든 스팬이 아닐경우 지워지도록 `removeSpan()`을 호출하는 방법을 쓸 수 밖에 없었습니다.

```kotlin
private fun removeSpanBeforeInsert(start: Int, count: Int) {
    val spannable: Spannable = text ?: return
    val anys = spannable.getSpans(start, start + count, Any::class.java)
    anys.forEach {
        if (it is AbsoluteSizeSpan || it is StyleSpan || it is ForegroundColorSpan || it is UnderlineSpan || it is CustomTypeFaceSpan)
            spannable.removeSpan(it)
    }
}
```

이는 기본적인 스팬은 `ParcelableSpan`을 구현했기 때문에 텍스트가 드래그해서 새로 만들어질 때, 자동으로 parceling, unparceling을 거쳐 새로 만들어져 나타난 것입니다.

하지만 이 스팬은 다른 안드로이드의 스팬과는 다르게 `ParcelableSpan`을 구현하지 않아 텍스트가 드래그 될때 스팬은 같이 복사되지 않아 해결될 수 있었습니다.

느낀점 : 스팬의 개수도 준 만큼, `setSpan()`, `removeSpan()`호출 횟수도 4배 이상 줄었고 `setSpan()`, `removeSpan()`을 최대한 적게 하는게 좋다는 것을 느꼈습니다. 또한 기존의 mutable한 span인 만큼 동적으로 드롭캡 속성을 바꿀 때 다시 `setSpan()`하지 않고, `invalidate()`를 통해 다시 그릴 수 있게 변경해야겠다고 생각했습니다.


### 6. 스팬의 각 스타일마다 bottleneck이 있는지 확인

span내 각 스타일중 오래 걸리는 특정 스타일이 있는지 확인했습니다.

위 `DropCapSpan` 내 각 스타일 apply 함수

```kotlin
private fun apply(textPaint: TextPaint) {
    applyTextSize(textPaint)
    applyUnderline(textPaint)
    applyTextColor(textPaint)
    applyTypefaceWithStyle(textPaint)
    applyLetterSpace(textPaint)
}
```

각 스타일마다 적용되는 시간을 비교해본 결과는 아래와 같습니다.

![1-8](https://user-images.githubusercontent.com/7623664/132101515-5aa81a16-d886-4f87-8e54-540f2d769700.png)

모든 스타일을 한꺼번에 적용해 삽입, 삭제하는 시간과 전체적으로 비슷했고 bottleneck은 없는 것으로 판단했습니다.

### 7. 같은 스팬을 다시 `setSpan()` vs 모든 스팬을 `removeSpan()`이후 `setSpan()`

그동안 저는 `removeSpan()`하고 `setSpan()`하는 것보다 다시 `setSpan()`하는 것이 더 낫다고 생각했습니다. 내부적인 과정을 보면 아래와 같습니다.

먼저 `removeSpan()`은 스팬이 지워지면서 내부적으로 스팬을 트리로 관리하기 위한 배열을 조정하고, `sendSpanRemoved()`를 호출해 `TextView`의 `SpanWatcher`가 `spanChange()`라는 메소드를 호출합니다.
이후 새로 `setSpan()`을 하면 다시 해당 스팬을 트리에 만들고, `sendSpanAdded()`가 호출되어 `TextView`의 `spanChange()`라는 메소드를 실행합니다.

<img width="778" alt="1-9" src="https://user-images.githubusercontent.com/7623664/132101523-a6bb021a-2271-4f78-b3dc-1c77301632e4.png">

반면, 다시 `setSpan()`을 할 경우 `SpannableStringBuilder`내에 스팬 인스턴스를 저장한  `HashMap`에서 해당 스팬이 있기 때문에 추가적인 큰 작업없이 `sendSpanChanged()`를 호출해 `TextView`의 `spanChange()`를 호출하게 됩니다.

<img width="530" alt="1-10" src="https://user-images.githubusercontent.com/7623664/132101529-ea5f52c4-ff88-496d-8853-eeced02d9f80.png">


`spanChange()`라는 메소드는 `TextView`에 스팬을 그리기 위한 작업을 하는 메소드여서 오래 걸리기 때문에 한번 호출하는게 낫다라고 생각했습니다.

하지만, 실제로 차이가 어느정도 날지 궁금했고 테스트 해보았습니다.

![1-11](https://user-images.githubusercontent.com/7623664/132101534-d308939f-2ebc-4b46-90c3-5ce7e9a57f2c.png)


결과 : 예상과 달리 모든 스팬을 지우는 작업을 할때 `removeSpan()`을 하고 `setSpan()`을 하는게 더 빠르게 되었고, 나머지는 비슷하기 때문에 `removeSpan()`을 하고 `setSpan()`을 하는 로직으로 바꾸게 되었습니다.

### 8. `Watcher`를 제거하고, 스팬을 변경한 다음, 다시 `Watcher`를 `setSpan()`하는 방법

내부 코드를 다시 보면 `setSpan()`, `removeSpan()`될 때마다 `SpanWatcher`를 호출하고, `spanChange()`를 호출해 매번 스팬을 다시 그리는 작업을 하니 모든 span을 set한 다음 `spanChange()`를 호출해 한번에 span이 그려지게 하면 좋을 것 같다고 생각했습니다.

<img width="325" alt="1-12" src="https://user-images.githubusercontent.com/7623664/132101542-9a336ab0-17b8-48d4-a7ec-08cbde769686.png">

<img width="747" alt="1-13" src="https://user-images.githubusercontent.com/7623664/132101551-9f6d52f8-1a99-4754-817c-15162a7d2b4f.png">

`SpanWatcher`와 `TextWatcher`를 모든 span을 처리하기 이전에 `removeSpan()`으로 없애면서 List에 인스턴스를 저장해 놓았습니다. 이후 모든 드롭캡 스팬을 `removeSpan()`, `setSpan()`한 다음 다시 저장해놓은 watcher 인스턴스를 다시 `setSpan()`함으로써 `TextView`의 `spanChange()`메소드로 스팬을 그려지게 처리했습니다.

```kotlin
//텍스트가 수정될 때마다 호출되는 함수
private fun invalidateDropCapSpan() {
    backUpChangeWatchers()
    //텍스트가 지워져 필요없는 드롭캡 삭제
    removeAllDropCapSpan(removeDropCaps)
    //모든 드롭캡 위치 다시 set
    setAllDropCapSpan()
    restoreChangeWatchers()
}

private val changeWatchers = mutableListOf<WatcherSpanData>()

//TextWatcher, SpanWatcher스팬을 지우면서 list에 넣습니다.
private fun backUpChangeWatchers() {
    changeWatchers.clear()

    val watchers = spannable.getSpans(0, spannable.length, NoCopySpan::class.java)
    watchers.forEach {
        if (it is TextWatcher || it is SpanWatcher) {
            changeWatchers.add(
                WatcherSpanData(
                    it,
                    spannable.getSpanStart(it),
                    spannable.getSpanEnd(it),
                    spannable.getSpanFlags(it)
                )
            )
            spannable.removeSpan(it)
        }
    }
}

//list에 저장된 스팬을 다시 setSpan()시킵니다.
private fun restoreChangeWatchers() {
    changeWatchers.forEach {
        if (it.start >= 0 && it.end <= spannable.length) {
            spannable.setSpan(it.what, it.start, it.end, it.flag)
        }
    }
}

```

결과 : 이전보다 더 빨라지게 되었습니다. 여기서 더 비교해보기 위해 `Watcher`를 제거한 다음 위 방법처럼 모든 스팬을 `removeSpan()`하고, 다시 `setSpan()`하고 `Watcher`를 다시 set하는게 빠를지, `Watcher`를 제거하고 기존의 방법인 지워지는 스팬만 `removeSpan()`하고, 나머지는 `setSpan()`하는게 더 빠를지 비교해보았습니다.

![1-14](https://user-images.githubusercontent.com/7623664/132101560-79aa432f-969e-4103-b4e3-88a05e2a9794.png)

그 결과 전체적으로 조금 더 빨라지게 되었고, 최종적으로 이 방법을 사용하게 되었습니다.

느낀점 : watcher를 지움으로써 `spanChange()`만 호출되지 않게 하는 것이 아니라 스팬을 관리하는 트리를 조정하는 `restoreInvariants()`라는 함수도 호출되지 않게 하면 어떨까 생각하게 되었습니다.

---

_부록 (이후 또 시도해본 것들)_

### 9. 리플렉션 시도

위 8번째 시도에서 느낀 대로 `SpannableStringBuilder`의 `setSpan()`에 `send`라는 파라미터를 false로 주는 `restoreInvariants()`, `spanChange()` 모두 호출되지 않도록하는 내부 함수를 리플렉션으로 시도해보려고 했습니다.

<img width="639" alt="1-15" src="https://user-images.githubusercontent.com/7623664/132101569-3307c7e4-2cc2-4837-a0c9-fc441c9bd764.png">

<img width="325" alt="1-16" src="https://user-images.githubusercontent.com/7623664/132101570-36cbb5ab-6e45-4744-9e66-616eb995c1f9.png">


```kotlin
//메소드가 불러와지지 않는 코드
private fun setSpanJavaReflection(what: Any, start: Int, end: Int, flags: Int) {
    val spannableStringBuilder: SpannableStringBuilder =
        text as? SpannableStringBuilder ?: return

    spannableStringBuilder::class.java.getDeclaredMethod(
        "setSpan",
        Boolean::class.java,
        Any::class.java,
        Int::class.java,
        Int::class.java,
        Int::class.java,
        Boolean::class.java
    ).apply {
        isAccessible = true
    }.invoke(spannableStringBuilder, false, what, start, end, flags, false)
}

//메소드가 불러와지지 않는 코드
private fun setSpanKotlinReflection(what: Any, start: Int, end: Int, flags: Int) {
    val spannableStringBuilder: SpannableStringBuilder =
        text as? SpannableStringBuilder ?: return

    SpannableStringBuilder::class
        .declaredMemberFunctions
        .firstOrNull { it.name == "setSpan" }
        ?.apply { isAccessible = true }
        ?.call(spannableStringBuilder, false, what, start, end, flags, true)
}
```

자바 리플렉션, 코틀린 리플렉션을 모두 시도했지만 해당 함수는 불러와지지 않았고, 실패하게 되었습니다. 이후 `SpannableStringBuilder`에 `declaredMethods()`를 호출해 모든 함수를 리플렉션했지만 제가 호출하고 싶었던 private한 `setSpan()`은 없었습니다.

하지만, 이 메소드를 호출해도 되는지 확인하기 위해 찾아보았습니다.

<img width="302" alt="1-17" src="https://user-images.githubusercontent.com/7623664/132101580-439834c9-2fa8-4d02-b453-eb7bd54d5b99.png">

`send`가 `false`가 되면 이 두 메소드가 호출되지 않는데, 2번째 줄에 있는 `sendSpanChanged()`의 경우 이미 워쳐를 제거한 기존 방법과 차이가 없었습니다. 차이가 있는 것은 바로 `restoreInvariants()`입니다.
`SpannableStringBuilder`에서 스팬은 내부적으로 이진 간격 트리에서 관리합니다. 이 트리는 배열로 구성되어있는데, 이 배열은 항상 적용되는 각 Span의 start값을 기준으로 정렬합니다. `restoreInvariants()`메소드에서 배열을 정렬해 트리를 재구성할 수 있게 담당해주는 역할을 하게 됩니다. 따라서 저는 스팬의 위치가 계속 설정할 때마다 바뀌게 되므로 `restoreInvariants()`는 반드시 호출되야한다고 판단했습니다.

추가적으로 `restoreInvariants()`에서는 배열을 정렬할 때 Insertion Sort를 쓰는데, 이는 원래 시간복잡도는 O(N^2)이지만, 배열이 대부분 정렬되있을 경우 O(N)시간복잡도에 수렴하는 정렬 알고리즘이기 때문에 이 메소드 때문에 시간이 딜레이된다고 판단하지 않았습니다. 

### 10. Span팩토리 생성

안드로이드의 스팬 권장사항을 보면 자체 `SpannableFactory`를 만들어 `TextView`에 새로운 텍스트 객체를 만들지 않게하면 더 좋다고 나와있었고, 시도해보았습니다.

<img width="765" alt="1-18" src="https://user-images.githubusercontent.com/7623664/132101586-13da02f7-bd1b-4502-91ce-2b59c214592d.png">

제가 사용하는 `TextView`의 버퍼 타입은 `Editable`이기 때문에 `EditableFactory`를 만들어 시도해보았습니다.

```kotlin
private val editableFactory = object : Editable.Factory() {
    override fun newEditable(source: CharSequence?): Editable {
        return source as Editable
    }
}

setEditableFactory(editableFactory)
```

결과 : 둘이 비슷한 결과였고, 이는 `TextView`내부에서 `Editable`일때 `EditableFactory`을 만들어 사용하기 때문에 결국 같은 효과라 생각했습니다.