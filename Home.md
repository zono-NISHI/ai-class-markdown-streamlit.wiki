# Streamlit チュートリアル説明資料

本資料は、Streamlit の基本的な5つのコンポーネントについて、  
それぞれ3つ以上のウィジェットをコード例付きで解説したチュートリアルです。

---

## 1. テキスト表示コンポーネント

テキスト表示コンポーネントは、アプリ内で説明やタイトル、見出しを表示するために使用します。

### 1-1. `st.title()`
**概要:**  
ページのタイトルを大きく表示します。アプリの主題を示す際に使用します。

```python
import streamlit as st  
st.title("売上分析アプリ")  
```


### 1-2. `st.header()`
**概要:**  
大きめの見出しを表示します。章やセクションを分けるときに使います。

```python
import streamlit as st  
st.header("1. 今月の売上状況")
```


### 1-3. `st.subheader()`
**概要:**  
中見出しを表示します。

```python
import streamlit as st  
st.subheader("1-1. 支店別売上比較")
```



### 1-4. `st.write()`
**概要:**  
テキストや変数・データフレームなどを簡単に出力できます。

```python
import streamlit as st  
st.write("これは write() で出力したテキストです。")
st.write({"店舗A": 100, "店舗B": 200})
```





### 1-5. `st.markdown()`
**概要:**  
Markdown 記法を使って太字・箇条書きなどを整形できます。

```python
import streamlit as st  
st.markdown("""
**目的**  // 太文字にする
このアプリでは、売上データを可視化します。

- 日次推移の確認  // リストにする
- 店舗別比較　　　// リストにする
""")

```









