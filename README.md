from statistics import mean, stdev

# Data pembelian
pembelian = [120000, 130000, 125000, 128000, 122000, 500000]

rata = mean(pembelian)
std = stdev(pembelian)

print(f"Rata-rata : Rp{rata:,.0f}")
print(f"Standar Deviasi : {std:,.0f}\n")

print("Hasil Deteksi Outlier:")
for nilai in pembelian:
    z_score = abs((nilai - rata) / std)
    if z_score > 2:
        print(f"Rp{nilai:,.0f} -> OUTLIER")
    else:
        print(f"Rp{nilai:,.0f} -> Normal")
