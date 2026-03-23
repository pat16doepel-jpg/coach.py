# coach.py
AI assistant coach
import streamlit as st
import pandas as pd

# --- APP SETUP ---
st.set_page_config(page_title="AI Manual Coach", layout="centered")
st.title("🤖 Personal AI Coach")
st.subheader("Daily Training & Nutrition Adjuster")

# --- STEP 1: MANUAL DATA INPUT ---
with st.expander("🌅 Morning Readiness (Enter data from your watch)", expanded=True):
    col1, col2 = st.columns(2)
    with col1:
        sleep_hrs = st.number_input("Sleep Duration (Hours)", 0.0, 14.0, 7.5)
        hrv = st.number_input("HRV (ms) - Today's Reading", 0, 200, 50)
        hrv_baseline = st.number_input("Your average HRV (Baseline)", 0, 200, 55)
    with col2:
        energy = st.slider("Subjective Energy (1-10)", 1, 10, 7)
        soreness = st.slider("Muscle Soreness (1-10)", 1, 10, 3)

# --- STEP 2: CALCULATING READINESS SCORE ---
# Logic: HRV drop of >10% is a red flag. Sleep < 7h is a penalty.
hrv_pct = (hrv / hrv_baseline) * 100
readiness_score = (energy * 5) + (sleep_hrs * 4) + (hrv_pct * 0.2) - (soreness * 2)
readiness_score = min(100, max(0, readiness_score)) # Keep between 0-100

st.divider()

# --- STEP 3: THE COACH'S DECISION ---
st.header(f"Today's Readiness: {int(readiness_score)}/100")

if readiness_score > 85:
    status = "🟢 GREEN LIGHT: PUSH"
    strength_adj = "Increase weights by 2.5-5% or add 1 set to compound lifts."
    cardio_adj = "Target: Zone 4/5 - High Intensity Intervals."
    carbs = "High: 4-6g per kg of bodyweight"
elif readiness_score > 60:
    status = "🟡 YELLOW LIGHT: PROCEED"
    strength_adj = "Stick to the plan. Target RPE 7-8 (2 reps in reserve)."
    cardio_adj = "Target: Zone 2/3 - Steady State."
    carbs = "Moderate: 2-3g per kg of bodyweight"
else:
    status = "🔴 RED LIGHT: PIVOT"
    strength_adj = "Reduce total sets by 50%. Focus on mobility and technique only."
    cardio_adj = "Active Recovery: 30 min walk or light yoga."
    carbs = "Low: <1.5g per kg of bodyweight (Keep protein high)"

# --- DISPLAYING THE DAILY PLAN ---
st.info(f"**Status:** {status}")

col_a, col_b = st.columns(2)
with col_a:
    st.write("### 💪 Training Target")
    st.write(f"**Strength:** {strength_adj}")
    st.write(f"**Cardio:** {cardio_adj}")

with col_b:
    st.write("### 🥗 Nutrition Target")
    st.write(f"**Carbs:** {carbs}")
    st.write("**Protein:** Constant 2g per kg")
    st.write("**Fats:** Remaining calories")

# --- STEP 4: SESSION FEEDBACK (Post-Workout) ---
st.divider()
with st.expander("🏋️‍♂️ Post-Workout Review"):
    actual_rpe = st.slider("Session RPE (How hard was it actually?)", 1, 10, 7)
    notes = st.text_area("Notes on performance:")
    if st.button("Save Daily Log"):
        st.success("Data logged! (In a full app, this would save to a database)")
