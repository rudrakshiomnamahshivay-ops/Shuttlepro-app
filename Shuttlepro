import streamlit as st

st.set_page_config(page_title="ShuttlePro Badminton", page_icon="🏸", layout="centered")

st.title("🏸 ShuttlePro: Badminton Pro Guide")
st.write("Court rules se lekar best rackets aur quiz tak—sab kuch ek jagah!")

# Tabs for clean navigation on mobile
tab1, tab2, tab3 = st.tabs(["📏 Rules & Court", "🎯 Racket Finder", "🏆 Badminton Quiz"])

with tab1:
    st.header("Official BWF Rules & Court")
    st.info("**Court Length:** 13.40m | **Doubles Width:** 6.10m | **Singles Width:** 5.18m")
    st.write("- **Net Height:** 1.524m (Center) aur 1.55m (Posts par)")
    st.write("- **Scoring:** 21 points ke best-of-3 games. 29-all par 30th point jeetne wala winner.")
    st.subheader("🥗 Quick Athlete Diet")
    st.write("- **Pre-Match:** Banana, Oats, ya Sweet Potato (Energy ke liye).")
    st.write("- **During Match:** Paani + Electrolytes / ORS.")
    st.write("- **Post-Match:** Paneer, Dal, Eggs, ya Dahi (Recovery ke liye).")

with tab2:
    st.header("Apne Liye Best Racket Chuno")
    style = st.selectbox("Tumhara playing style kya hai?", ["Power & Heavy Smash", "Fast Speed & Defense", "Balanced Control"])
    budget = st.radio("Tumhara budget kya hai?", ["Under ₹2,000 (Beginner)", "₹2,000 - ₹5,000 (Intermediate)", "Above ₹5,000 (Pro)"])
    
    if st.button("Best Racket Dikhao"):
        if style == "Power & Heavy Smash":
            st.success(f"**Recommendation ({budget}):** Head-Heavy Racket lo! Top Picks: **Yonex Astrox series** ya **Li-Ning G-Force**.")
        elif style == "Fast Speed & Defense":
            st.success(f"**Recommendation ({budget}):** Head-Light Racket lo! Top Picks: **Yonex Nanoflare series** ya **Victor Jetspeed**.")
        else:
            st.success(f"**Recommendation ({budget}):** Even-Balance Racket lo! Top Picks: **Yonex Arcsaber series** ya **Carlton Kinesis**.")

with tab3:
    st.header("Test Your Badminton IQ")
    q1 = st.radio("1. Doubles court ki width kitni hoti hai?", ["5.18 meters", "6.10 meters", "7.00 meters"])
    q2 = st.radio("2. Center mein net ki height kitni hoti hai?", ["1.524 meters", "1.55 meters", "1.60 meters"])
    
    if st.button("Score Check Karo"):
        score = 0
        if q1 == "6.10 meters":
            score += 1
        if q2 == "1.524 meters":
            score += 1
        st.balloons()
        st.subheader(f"🎉 Tumhara Score: {score} / 2")
