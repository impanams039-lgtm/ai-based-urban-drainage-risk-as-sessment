import streamlit as st
import pandas as pd

st.set_page_config(
    page_title="Urban Drainage Risk Assessment",
    page_icon="🌧️",
    layout="wide"
)

st.title("AI-Based Urban Drainage Risk Assessment")
st.write(
    "A smart system to monitor garbage accumulation, "
    "drainage blockages, water stagnation and overflow risks."
)

# Risk classification
def calculate_risk(garbage, blockage, water_level, stagnation):

    if water_level >= 80 or (
        blockage == "Yes" and water_level >= 60
    ):
        return "High"

    elif (
        garbage == "Yes"
        or blockage == "Yes"
        or water_level >= 40
        or stagnation == "Yes"
    ):
        return "Medium"

    else:
        return "Low"


# Sample drainage data
sample_data = [
    {
        "Location": "Area A",
        "Garbage": "Yes",
        "Blockage": "Yes",
        "Water Level (cm)": 85,
        "Stagnation": "Yes",
        "Latitude": 12.9716,
        "Longitude": 77.5946
    },
    {
        "Location": "Area B",
        "Garbage": "Yes",
        "Blockage": "No",
        "Water Level (cm)": 50,
        "Stagnation": "Yes",
        "Latitude": 12.9352,
        "Longitude": 77.6245
    },
    {
        "Location": "Area C",
        "Garbage": "No",
        "Blockage": "No",
        "Water Level (cm)": 20,
        "Stagnation": "No",
        "Latitude": 12.9141,
        "Longitude": 77.6101
    }
]

if "records" not in st.session_state:
    st.session_state.records = sample_data.copy()


# Add drainage report
st.header("1. Add Drainage Report")

with st.form("drainage_form"):

    location = st.text_input("Location Name")

    garbage = st.selectbox(
        "Garbage Accumulation",
        ["Yes", "No"]
    )

    blockage = st.selectbox(
        "Drainage Blockage",
        ["Yes", "No"]
    )

    water_level = st.number_input(
        "Water Level (cm)",
        min_value=0,
        max_value=200,
        value=20
    )

    stagnation = st.selectbox(
        "Water Stagnation",
        ["Yes", "No"]
    )

    latitude = st.number_input(
        "Latitude",
        value=12.9716,
        format="%.6f"
    )

    longitude = st.number_input(
        "Longitude",
        value=77.5946,
        format="%.6f"
    )

    submitted = st.form_submit_button("Submit Report")

    if submitted:

        if not location.strip():
            st.error("Please enter a location name.")

        else:
            st.session_state.records.append({
                "Location": location,
                "Garbage": garbage,
                "Blockage": blockage,
                "Water Level (cm)": water_level,
                "Stagnation": stagnation,
                "Latitude": latitude,
                "Longitude": longitude
            })

            st.success("Report added successfully!")


# Prepare dashboard
df = pd.DataFrame(st.session_state.records)

df["Risk Level"] = df.apply(
    lambda row: calculate_risk(
        row["Garbage"],
        row["Blockage"],
        row["Water Level (cm)"],
        row["Stagnation"]
    ),
    axis=1
)


# Dashboard metrics
st.divider()
st.header("2. Drainage Monitoring Dashboard")

col1, col2, col3, col4 = st.columns(4)

col1.metric("Total Locations", len(df))

col2.metric(
    "High Risk",
    (df["Risk Level"] == "High").sum()
)

col3.metric(
    "Medium Risk",
    (df["Risk Level"] == "Medium").sum()
)

col4.metric(
    "Low Risk",
    (df["Risk Level"] == "Low").sum()
)


# Display drainage records
st.header("3. Drainage Risk Records")
st.dataframe(df, use_container_width=True)


# Risk analysis chart
st.header("4. Risk Level Analysis")

risk_counts = (
    df["Risk Level"]
    .value_counts()
    .reindex(["High", "Medium", "Low"], fill_value=0)
)

st.bar_chart(risk_counts)


# Location mapping
st.header("5. Affected Location Map")

map_data = df[["Latitude", "Longitude"]].dropna()

st.map(map_data)


# Problem analysis
st.header("6. Drainage Problem Analysis")

col1, col2 = st.columns(2)

with col1:
    st.subheader("Garbage Accumulation")
    st.bar_chart(df["Garbage"].value_counts())

with col2:
    st.subheader("Drainage Blockages")
    st.bar_chart(df["Blockage"].value_counts())


# Download report
st.header("7. Download Project Report")

csv = df.to_csv(index=False).encode("utf-8")

st.download_button(
    label="Download Drainage Report CSV",
    data=csv,
    file_name="drainage_risk_report.csv",
    mime="text/csv"
)


st.divider()

st.info(
    "This prototype uses sample data and predefined "
    "risk classification rules. Live IoT sensors, "
    "GPS and AI image recognition require further integration."
)

st.caption(
    "AI Student Fellowship Project | 2026"
)
