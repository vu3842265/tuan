import streamlit as st
import json
import os
from datetime import date, datetime

# Cấu hình Web App (Streamlit tự động thích ứng Dark Mode theo máy bạn)
st.set_page_config(page_title="To-Do List", page_icon="✨", layout="centered")

FILE_NAME = "todo_data.json"

# --- LOGIC LƯU TRỮ ---
def load_data():
    if os.path.exists(FILE_NAME):
        with open(FILE_NAME, "r", encoding="utf-8") as f:
            return json.load(f)
    return []

def save_data(tasks):
    with open(FILE_NAME, "w", encoding="utf-8") as f:
        json.dump(tasks, f, ensure_ascii=False, indent=2)

if "tasks" not in st.session_state:
    st.session_state.tasks = load_data()

# --- GIAO DIỆN ---
st.title("✨ Công Việc Của Tôi")

# Thống kê
total = len(st.session_state.tasks)
completed = sum(1 for t in st.session_state.tasks if t["completed"])
if total == 0:
    st.caption("Hôm nay bạn muốn làm gì?")
elif total == completed:
    st.caption("Tuyệt vời, bạn đã hoàn thành mọi việc! ✨")
else:
    st.caption(f"Còn **{total - completed}/{total}** việc chưa hoàn thành")

# Form thêm công việc
with st.form("add_form", clear_on_submit=True):
    task_text = st.text_input("Viết gì đó cần làm...")
    col1, col2 = st.columns(2)
    task_date = col1.date_input("Ngày hết hạn", min_value=date.today())
    # Lưu trọng số ưu tiên: Cao=3, Trung bình=2, Thấp=1
    task_priority = col2.selectbox("Mức ưu tiên", ["🔴 Ưu tiên Cao", "🟡 Trung bình", "🟢 Ưu tiên Thấp"], index=1)
    
    if st.form_submit_button("Thêm công việc"):
        if task_text.strip():
            new_task = {
                "id": str(datetime.now().timestamp()),
                "text": task_text.strip(),
                "completed": False,
                "deadline": str(task_date),
                "priority_label": task_priority,
                "priority_weight": 3 if "Cao" in task_priority else (1 if "Thấp" in task_priority else 2)
            }
            st.session_state.tasks.append(new_task)
            save_data(st.session_state.tasks)
            st.rerun()

st.divider()

# Tab phân loại (Lọc)
tab_all, tab_pending, tab_done = st.tabs(["Tất cả", "Chưa xong", "Đã xong"])

# Hàm hiển thị danh sách công việc
def render_task_list(filter_type):
    # Lọc danh sách
    filtered_tasks = st.session_state.tasks
    if filter_type == "pending":
        filtered_tasks = [t for t in filtered_tasks if not t["completed"]]
    elif filter_type == "completed":
        filtered_tasks = [t for t in filtered_tasks if t["completed"]]
        
    # Sắp xếp giống app HTML: Chưa xong trên cùng > Mức ưu tiên
    filtered_tasks = sorted(
        filtered_tasks, 
        key=lambda x: (x["completed"], -x["priority_weight"])
    )

    if not filtered_tasks:
        st.info("Không có công việc nào ở đây. 🎉")
        return

    for t in filtered_tasks:
        # Tính toán ngày hết hạn
        days_left_text = ""
        dl_date = datetime.strptime(t["deadline"], "%Y-%m-%d").date()
        diff_days = (dl_date - date.today()).days
        
        if not t["completed"]:
            if diff_days < 0:
                days_left_text = f"| ⚠️ Quá hạn {abs(diff_days)} ngày"
            elif diff_days == 0:
                days_left_text = f"| 🔥 Hạn: Hôm nay"
            elif diff_days <= 2:
                days_left_text = f"| ⏳ Còn {diff_days} ngày"
            else:
                days_left_text = f"| ⏱ Còn {diff_days} ngày"

        # Hiển thị
        col1, col2, col3 = st.columns([0.1, 0.8, 0.1])
        
        # 1. Checkbox
        is_done = col1.checkbox("", value=t["completed"], key=f"chk_{t['id']}")
        if is_done != t["completed"]:
            for main_t in st.session_state.tasks:
                if main_t["id"] == t["id"]:
                    main_t["completed"] = is_done
            save_data(st.session_state.tasks)
            st.rerun()
            
        # 2. Text và Metadata
        text_style = f"~~{t['text']}~~" if t["completed"] else t['text']
        col2.markdown(f"**{text_style}**  \n<small>{t['priority_label']} {days_left_text}</small>", unsafe_allow_html=True)
        
        # 3. Nút Xóa
        if col3.button("❌", key=f"del_{t['id']}"):
            st.session_state.tasks = [task for task in st.session_state.tasks if task["id"] != t["id"]]
            save_data(st.session_state.tasks)
            st.rerun()

# Đổ dữ liệu vào Tab
with tab_all: render_task_list("all")
with tab_pending: render_task_list("pending")
with tab_done: render_task_list("completed")
