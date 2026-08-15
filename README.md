import streamlit as st
import base64
from openai import OpenAI

st.set_page_config(page_title="學測英文劃線單字掃描器", page_icon="📚")
st.title("📚 學測英文劃線單字掃描器")
st.caption("拍照上傳閱讀測驗，自動辨識螢光筆單字、排除簡單字並標示學測 Level！")

# 優先讀取後台設定的 Secrets，如果沒有則顯示側邊欄輸入框
api_key = st.secrets.get("OPENAI_API_KEY", "")

if not api_key:
    api_key = st.sidebar.text_input("請輸入 OpenAI API Key", type="password")

uploaded_file = st.file_uploader("選擇或拍攝照片...", type=["jpg", "jpeg", "png"])

if uploaded_file:
    st.image(uploaded_file, caption="已上傳的照片", use_container_width=True)
    
    if st.button("🔍 開始分析劃線單字", type="primary"):
        if not api_key:
            st.error("請先輸入 OpenAI API Key！")
        else:
            client = OpenAI(api_key=api_key)
            with st.spinner("AI 正在辨識螢光筆單字並分類中..."):
                bytes_data = uploaded_file.getvalue()
                base64_image = base64.b64encode(bytes_data).decode('utf-8')
                
                prompt = """
                請分析圖片中用螢光筆（或劃線/劃重點）標註出來的英文單字或片語。
                【過濾規則】：
                1. 自動排除國中 2000 基礎單字（如 important, foreign, standard 等簡單字）。
                2. 只保留高中學測 Levels 3~6 的重點單字。
                
                【輸出格式】：
                請輸出 JSON 格式，結構如下：
                {
                  "words": [
                    {
                      "word": "單字",
                      "level": "學測等級(例如 Level 4)",
                      "pos": "詞性(例如 v., n., adj.)",
                      "translation": "繁體中文釋義",
                      "example": "簡短學測例句"
                    }
                  ]
                }
                """
                
                try:
                    response = client.chat.completions.create(
                        model="gpt-4o-mini",
                        response_format={"type": "json_object"},
                        messages=[
                            {
                                "role": "user",
                                "content": [
                                    {"type": "text", "text": prompt},
                                    {
                                        "type": "image_url",
                                        "image_url": {"url": f"data:image/jpeg;base64,{base64_image}"}
                                    }
                                ]
                            }
                        ]
                    )
                    
                    import json
                    result = json.loads(response.choices[0].message.content)
                    words = result.get("words", [])
                    
                    if not words:
                        st.warning("沒有偵測到明顯的螢光筆標註，或劃線字皆為基礎單字。")
                    else:
                        st.success(f"✨ 分析完成！為你整理出 {len(words)} 個學測重點單字：")
                        for item in words:
                            col1, col2 = st.columns([3, 1])
                            with col1:
                                st.markdown(f"### **{item['word']}** `{item['level']}`")
                                st.write(f"**詞性釋義：** [{item['pos']}] {item['translation']}")
                                st.caption(f"**例句：** {item['example']}")
                            with col2:
                                tts_code = f"""
                                <button onclick="window.speechSynthesis.speak(new SpeechSynthesisUtterance('{item['word']}'))" 
                                        style="padding: 10px 15px; background-color: #4CAF50; color: white; border: none; border-radius: 5px; cursor: pointer;">
                                    🔊 聽發音
                                </button>
                                """
                                st.components.v1.html(tts_code, height=50)
                            st.divider()
                except Exception as e:
                    st.error(f"分析失敗，錯誤資訊: {e}")
