harga = float(input("harga"))

if harga >= 1000000:
    diskon = 0,1 * harga

total = harga - diskon
print("total bayar", total) 
