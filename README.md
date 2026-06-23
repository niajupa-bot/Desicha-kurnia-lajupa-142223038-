import streamlit as st
import pandas as pd
import matplotlib.pyplot as plt

# Konfigurasi halaman
st.set_page_config(
    page_title="Data Mining Pelanggan",
    page_icon="📊",
    layout="wide"
)

st.title("📊 Dashboard Data Mining Pelanggan")

# Upload File
uploaded_file = st.file_uploader(
    "Upload Dataset CSV",
    type=["csv"]
)

if uploaded_file is not None:

    # Membaca file CSV
    df = pd.read_csv(uploaded_file)

    # Membersihkan nama kolom
    df.columns = df.columns.str.strip()

    # Preview Data
    st.subheader("📋 Preview Dataset")
    st.dataframe(df.head())

    # Informasi Dataset
    st.subheader("📑 Informasi Dataset")
    st.write(f"Jumlah Baris : {df.shape[0]}")
    st.write(f"Jumlah Kolom : {df.shape[1]}")

    # Menampilkan nama kolom
    st.subheader("📝 Nama Kolom")
    st.write(df.columns.tolist())

    # Statistik Deskriptif
    st.subheader("📈 Statistik Deskriptif")
    st.dataframe(df.describe())

    # KPI
    st.subheader("📊 Ringkasan Data")

    col1, col2, col3 = st.columns(3)

    with col1:
        st.metric(
            "Total Pendapatan",
            f"Rp {df['Pendapatan'].sum():,.0f}"
        )

    with col2:
        st.metric(
            "Total Penjualan",
            f"Rp {df['Total'].sum():,.0f}"
        )

    with col3:
        st.metric(
            "Jumlah Pelanggan",
            df.shape[0]
        )

    # Histogram Pendapatan
    st.subheader("💰 Distribusi Pendapatan")

    fig, ax = plt.subplots()

    ax.hist(df["Pendapatan"], bins=10)

    ax.set_xlabel("Pendapatan")
    ax.set_ylabel("Jumlah Pelanggan")

    st.pyplot(fig)

    # Grafik Produk
    st.subheader("🛍 Jumlah Produk Terjual")

    produk_count = df["Produk"].value_counts()

    st.bar_chart(produk_count)

    # Grafik Jenis Kelamin
    st.subheader("👨‍🦰👩‍🦰 Distribusi Jenis Kelamin")

    gender_count = df["Jenis Kelamin"].value_counts()

    st.bar_chart(gender_count)

    # Tingkat Kepuasan
    st.subheader("⭐ Tingkat Kepuasan Pelanggan")

    kepuasan = df["Tingkat Kepuasan"].value_counts()

    st.bar_chart(kepuasan)

    # Data Lengkap
    st.subheader("📄 Data Lengkap")
    st.dataframe(df)

else:
    st.info("Silakan upload dataset CSV terlebih dahulu.")
