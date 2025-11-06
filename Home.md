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


---


## 2. データ表示コンポーネント

表・JSON・数値などのデータを視覚的に表示するためのコンポーネントです。

### 2-1. `st.table()`
**概要:**  
静的な表を表示します。

```python
import streamlit as st  
import pandas as pd
df = pd.DataFrame({
    "Fruit": ["Apple", "Banana", "Orange"],
    "Sales": [10, 20, 30]
})
st.table(df)

```


### 2-2. `st.dataframe()`
**概要:**  
動的な表を表示。並び替えやスクロールが可能です。

```python
import streamlit as st  
st.dataframe(df)
```


### 2-3. `st.json()`
**概要:**  
JSON形式（辞書型）データを整形して表示します。

```python
import streamlit as st  
st.json({
    "name": "John",
    "age": 25,
    "skills": ["Python", "Streamlit", "SQL"]
})
```



### 2-4. `st.metric()`
**概要:**  
KPI（数値）とその増減を表示します。

```python
import streamlit as st  
st.metric(label="売上高", value="¥1,000,000", delta="+5%")
```



---

## 3. 入力ウィジェット（インタラクティブコンポーネント）

ユーザーからの入力を受け取り、処理を動的に変えるためのコンポーネントです。

### 3-1. `st.text_input()`
**概要:**  
テキスト入力欄を表示します。

```python
import streamlit as st  
name = st.text_input("あなたの名前を入力してください")
st.write("入力された名前:", name)
```


### 3-2. `st.number_input()`
**概要:**  
数値を入力する欄を表示します。

```python
import streamlit as st  
age = st.number_input("年齢を入力してください", min_value=0, max_value=120, value=20)
st.write(f"あなたの年齢は {age} 歳です。")
```


### 3-3. `st.selectbox()`
**概要:**  
リストから1つ選択できるドロップダウンを表示します。

```python
import streamlit as st  
option = st.selectbox("好きな言語を選んでください", ["Python", "Java", "C++"])
st.write("選択された言語:", option)
```



### 3-4. `st.slider()`
**概要:**  
スライダーで数値を入力できます。

```python
import streamlit as st  
level = st.slider("学習量（0〜100）", 0, 100, 50)
st.write("現在の学習量:", level)
```





### 3-5. `st.button()`
**概要:**  
ボタンを押したときに処理を実行します。

```python
import streamlit as st  
if st.button("送信"):
    st.success("ボタンが押されました！")
```


---



## 4. レイアウトコンポーネント

ページ上の要素を整理して見やすく配置するためのコンポーネントです。

### 4-1. `st.columns()`
**概要:**  
複数のカラム（列）に分けて横並びに配置します。

```python
import streamlit as st  
col1, col2 = st.columns(2)

with col1:
    st.write("左カラムの内容")

with col2:
    st.write("右カラムの内容")

```


### 4-2. `st.sidebar`
**概要:**  
画面左側のサイドバーにメニューや入力欄を配置します。

```python
import streamlit as st  
st.sidebar.title("メニュー")
page = st.sidebar.selectbox("ページ選択", ["ホーム", "設定", "分析"])
st.write("選択中のページ:", page)

```


### 4-3. `st.expander()`
**概要:**  
詳細説明を折りたたんで非表示にできます。

```python
import streamlit as st  
with st.expander("詳細を表示"):
    st.write("ここに詳細説明を記述します。")

```



### 4-4. `st.tabs()`
**概要:**  
複数のタブを作成し、タブごとに内容を分けられます。

```python
import streamlit as st  
tab1, tab2 = st.tabs(["データ", "グラフ"])

with tab1:
    st.write("ここに表を表示")
with tab2:
    st.write("ここにグラフを表示")

```



---



## 5. ステータス表示コンポーネント

アプリの状態（成功・失敗・注意など）をユーザーに伝えるためのコンポーネントです。

### 5-1. `st.success()`
**概要:**  
処理の成功を緑色で表示します。

```python
import streamlit as st  
st.success("登録が完了しました！")

```


### 5-2. `st.error()`
**概要:**  
エラーや失敗を赤色で表示します。

```python
import streamlit as st  
st.error("エラーが発生しました。入力内容を確認してください。")

```


### 5-3. `st.warning()`
**概要:**  
注意を促す黄色のメッセージを表示します。

```python
import streamlit as st  
st.warning("この機能はテスト中です。")

```



### 5-4. `st.info()`
**概要:**  
補足情報を青色のボックスで表示します。

```python
import streamlit as st  
st.info("このアプリは学習目的で作成されています。")

```





### 5-5. `st.progress()`
**概要:**  
進捗バーを表示して処理の進行状況を示します。

```python
import streamlit as st  
import time
progress_bar = st.progress(0)
for i in range(100):
    time.sleep(0.02)
    progress_bar.progress(i + 1)
st.success("処理が完了しました。")

```











