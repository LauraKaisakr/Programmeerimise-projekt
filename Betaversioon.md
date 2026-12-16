´´´Python
# Projekt: Külmkapihaldur
# Autorid: Laura Kaisa Kreitzberg, Katariina Järvan
#
# Käivitamisjuhend:
# Programm on kirjutatud Python 3-s ja kasutab ainult sisseehitatud teeke
# (tkinter, datetime, pathlib, urllib, webbrowser), midagi eraldi paigaldama ei pea.
# Käivitamiseks ava see fail ja vajuta Run (või käsureal: python Külmkapihaldur.py).
# Toiduained salvestatakse automaatselt samasse kausta faili 'toidud.txt'.

from datetime import datetime
from pathlib import Path
from urllib.parse import quote
import tkinter as tk
from tkinter import messagebox, simpledialog
import webbrowser

# Andmefaili asukoht samas kaustas programmiga
FAILI_TEE = Path(__file__).parent / "toidud.txt"


# ANDMETÖÖTLUSE FUNKTSIOONID

def salvesta_faili(toidud):
    """Salvestab toiduained faili."""
    with open(FAILI_TEE, "w", encoding="utf-8") as fail:
        for toit in toidud:
            fail.write(f"{toit['nimi']} {toit['kuupäev'].strftime('%d.%m.%Y')}\n")


def loe_failist():
    """Loeb toiduained failist."""
    toidud = []
    try:
        with open(FAILI_TEE, "r", encoding="utf-8") as fail:
            for rida in fail:
                rida = rida.strip()
                if not rida:
                    continue
                osad = rida.rsplit(" ", 1)
                if len(osad) != 2:
                    continue
                try:
                    kuupaev = datetime.strptime(osad[1], "%d.%m.%Y").date()
                    toidud.append({"nimi": osad[0], "kuupäev": kuupaev})
                except ValueError:
                    continue
    except FileNotFoundError:
        pass
    return toidud


def sorteeri(toidud):
    """Tagastab toiduained aegumiskuupäeva järgi järjestatuna."""
    return sorted(toidud, key=lambda toit: toit["kuupäev"])


def ehita_retsepti_link(nimed):
    """Ehitab Google'i retseptiotsingu lingi toiduainete nimedest."""
    return "https://www.google.com/search?q=" + quote("retsept " + " ".join(nimed))


# ALGVÄÄRTUSED

tänane = datetime.now().date()
toidud = sorteeri(loe_failist())


# KASUTAJALIIDESE FUNKTSIOONID 

def uuenda_nimekiri():
    """Värskendab põhinimekirja ja määrab staatused koos värvidega."""
    nimekiri.delete(0, tk.END)
    global toidud
    toidud = sorteeri(toidud)

    for toit in toidud:
        päevad = (toit["kuupäev"] - tänane).days
        if päevad < 0:
            staatus = "AEGUNUD"
            värv = "#d9534f"  # punane
        elif päevad == 0:
            staatus = "Aegub täna"
            värv = "#e67e22"  # oranž
        elif päevad <= 3:
            staatus = "Aegub varsti"
            värv = "#d4a017"  # tumekollane
        else:
            staatus = "Kehtiv"
            värv = "#2e7d32"  # roheline

        tekst = f"{toit['nimi']} - {toit['kuupäev'].strftime('%d.%m.%Y')} - {staatus}"
        nimekiri.insert(tk.END, tekst)
        nimekiri.itemconfig(tk.END, fg=värv)


def lisa_toit():
    """Lisab uue toiduaine nimekirja ja salvestab faili."""
    nimi = nime_sisend.get().strip()
    kp_tekst = kuupaeva_sisend.get().strip()

    if not nimi:
        messagebox.showwarning("Puuduv nimi", "Palun sisesta toiduaine nimi!")
        return

    try:
        kuupäev = datetime.strptime(kp_tekst, "%d.%m.%Y").date()
    except ValueError:
        messagebox.showerror("Vigane kuupäev", "Sisesta kuupäev kujul päev.kuu.aasta (nt 25.12.2026).")
        return

    toidud.append({"nimi": nimi, "kuupäev": kuupäev})
    salvesta_faili(toidud)
    nime_sisend.delete(0, tk.END)
    kuupaeva_sisend.delete(0, tk.END)
    uuenda_nimekiri()


def naita_aegunud_aken():
    """Kuvab eraldi aknas kõik aegunud toiduained."""
    aegunud = [t for t in toidud if t["kuupäev"] < tänane]
    if not aegunud:
        messagebox.showinfo("Aegunud toiduained", "Aegunud toiduaineid ei ole.")
    else:
        read = [f"{toit['nimi']} - VISKA ÄRA!" for toit in aegunud]
        messagebox.showwarning("Aegunud toiduained", "\n".join(read))


def naita_lahimaid_aken():
    """Kuvab kõige lähemal aeguvad toiduained ja pakub retseptiotsingut."""
    if not toidud:
        messagebox.showinfo("Lähimad aegujad", "Külmkapis ei ole toiduaineid.")
        return

    tulevased = [t for t in toidud if t["kuupäev"] >= tänane]
    if not tulevased:
        messagebox.showinfo("Lähimad aegujad", "Kõik toiduained on aegunud.")
        return

    kõige_lähem = min(t["kuupäev"] for t in tulevased)
    lähimad = [t for t in tulevased if t["kuupäev"] == kõige_lähem]

    read = []
    for toit in lähimad:
        päevad = (toit["kuupäev"] - tänane).days
        read.append(f"{toit['nimi']} - aegumiseni {päevad} päeva")

    nimed = [t["nimi"] for t in lähimad]
    tekst = (
        "\n".join(read)
        + f"\n\n--- RETSEPTISOOVITUS ---\nProovi retsepti nende toiduainetega: {' '.join(nimed)}"
        + "\n\nKas soovid retseptiotsingu brauseris avada?"
    )
    if messagebox.askyesno("Kõige lähemal aegumisele", tekst):
        webbrowser.open(ehita_retsepti_link(nimed))


def muuda_valitud():
    """Võimaldab muuta nimekirjast valitud toiduaine nime ja/või kuupäeva."""
    valikud = nimekiri.curselection()
    if len(valikud) != 1:
        messagebox.showinfo("Info", "Vali nimekirjast täpselt üks toiduaine, mida muuta.")
        return

    toit = toidud[valikud[0]]

    uus_nimi = simpledialog.askstring(
        "Muuda nime",
        f"Praegune nimi: {toit['nimi']}\nSisesta uus nimi (või jäta tühjaks):",
        parent=aken,
    )
    if uus_nimi is None:
        return
    if uus_nimi.strip():
        toit["nimi"] = uus_nimi.strip()

    praegune_kp = toit["kuupäev"].strftime("%d.%m.%Y")
    uus_kp = simpledialog.askstring(
        "Muuda kuupäeva",
        f"Praegune kuupäev: {praegune_kp}\nSisesta uus kuupäev (päev.kuu.aasta) või jäta tühjaks:",
        parent=aken,
    )
    if uus_kp is None:
        return
    if uus_kp.strip():
        try:
            toit["kuupäev"] = datetime.strptime(uus_kp.strip(), "%d.%m.%Y").date()
        except ValueError:
            messagebox.showerror("Vigane kuupäev", "Kuupäev jäeti muutmata (kasuta kuju päev.kuu.aasta).")

    salvesta_faili(toidud)
    uuenda_nimekiri()


def kustuta_valitud():
    """Kustutab nimekirjast valitud toiduaine(d)."""
    valikud = nimekiri.curselection()
    if not valikud:
        messagebox.showinfo("Info", "Vali nimekirjast toiduaine(d), mida kustutada.")
        return

    kustutatud = [toidud[i]["nimi"] for i in valikud]
    """Kustutame tagantpoolt ettepoole, et indeksid ei nihkuks"""
    for indeks in reversed(valikud):
        del toidud[indeks]

    salvesta_faili(toidud)
    uuenda_nimekiri()
    messagebox.showinfo("Kustutatud", "Kustutati: " + ", ".join(kustutatud))


def kustuta_koik():
    """Kustutab kogu nimekirja pärast kasutaja kinnitust."""
    if not toidud:
        messagebox.showinfo("Info", "Külmkapis ei ole toiduaineid.")
        return

    if messagebox.askyesno("Kinnitus", "Kas oled kindel, et soovid KÕIK toiduained kustutada?"):
        toidud.clear()
        salvesta_faili(toidud)
        uuenda_nimekiri()
        messagebox.showinfo("Tehtud", "Kogu nimekiri on kustutatud.")


def otsi_retsept():
    """Avab brauseris retseptiotsingu valitud (või kuni 3 lähima) aegumata toiduainega."""
    sobivad = [t for t in toidud if t["kuupäev"] >= tänane]
    if not sobivad:
        messagebox.showinfo("Info", "Retseptiotsinguks ei ole sobivaid (aegumata) toiduaineid.")
        return

    valikud = nimekiri.curselection()
    if valikud:
        valitud = [toidud[i] for i in valikud if toidud[i]["kuupäev"] >= tänane]
        if not valitud:
            messagebox.showwarning("Hoiatus", "Valitud toiduained on aegunud! Vali aegumata toiduained.")
            return
    else:
        valitud = sobivad[:3]

    nimed = [t["nimi"] for t in valitud]
    webbrowser.open(ehita_retsepti_link(nimed))


# AKNA ÜLESEHITUS JA KÄIVITAMINE

aken = tk.Tk()
aken.title(f"Külmkapihaldur ({tänane.strftime('%d.%m.%Y')})")
aken.geometry("560x500")

# Toiduaine lisamise ala
sisend_raam = tk.Frame(aken, pady=10)
sisend_raam.pack(fill=tk.X, padx=15)

tk.Label(sisend_raam, text="Toiduaine:").grid(row=0, column=0, sticky="w")
nime_sisend = tk.Entry(sisend_raam, width=28)
nime_sisend.grid(row=0, column=1, padx=5, pady=2)

tk.Label(sisend_raam, text="Kuupäev (pp.kk.aaaa):").grid(row=1, column=0, sticky="w")
kuupaeva_sisend = tk.Entry(sisend_raam, width=28)
kuupaeva_sisend.grid(row=1, column=1, padx=5, pady=2)

tk.Button(sisend_raam, text="Lisa", width=12, command=lisa_toit).grid(row=0, column=2, rowspan=2, padx=10)

# Toiduainete nimekiri
nimekiri = tk.Listbox(aken, selectmode=tk.EXTENDED, font=("Arial", 10))
nimekiri.pack(fill=tk.BOTH, expand=True, padx=15, pady=5)

# Nuppude rida 1 (vaated ja retseptid)
rida1 = tk.Frame(aken, pady=4)
rida1.pack()
tk.Button(rida1, text="Aegunud", command=naita_aegunud_aken, width=16).pack(side=tk.LEFT, padx=4)
tk.Button(rida1, text="Lähimad aegujad", command=naita_lahimaid_aken, width=16).pack(side=tk.LEFT, padx=4)
tk.Button(rida1, text="Otsi retsepte", command=otsi_retsept, width=16).pack(side=tk.LEFT, padx=4)

# Nuppude rida 2 (muutmine ja kustutamine)
rida2 = tk.Frame(aken, pady=4)
rida2.pack(pady=(0, 10))
tk.Button(rida2, text="Muuda valitud", command=muuda_valitud, width=16).pack(side=tk.LEFT, padx=4)
tk.Button(rida2, text="Kustuta valitud", command=kustuta_valitud, width=16).pack(side=tk.LEFT, padx=4)
tk.Button(rida2, text="Kustuta kõik", command=kustuta_koik, width=16).pack(side=tk.LEFT, padx=4)

# Täidame nimekirja ja käivitame programmi
uuenda_nimekiri()
aken.mainloop()

´´´
