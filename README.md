import tkinter as tk

def selecionar_andar(andar):
    status_label.config(text=f"Andar selecionado: {andar}")

def selecionar_base(base):
    global base_selecionada
    base_selecionada = base
    status_label.config(text=f"Base selecionada: {base}")

def roubar():
    if base_selecionada:
        status_label.config(text=f"Roubando... Retornando para {base_selecionada}")
    else:
        status_label.config(text="Selecione uma base antes de roubar")

def parar():
    status_label.config(text="Ação interrompida")

root = tk.Tk()
root.title("Menu")

base_selecionada = None

# Andares
andar_frame = tk.LabelFrame(root, text="Andares")
andar_frame.pack(padx=10, pady=5)
for andar in ["1", "2", "3"]:
    tk.Button(andar_frame, text=andar,
              command=lambda a=andar: selecionar_andar(a)).pack(side="left", padx=5)

# Bases
base_frame = tk.LabelFrame(root, text="Bases")
base_frame.pack(padx=10, pady=5)
bases = []  # adicione dinamicamente conforme necessário
for base in bases:
    tk.Button(base_frame, text=base,
              command=lambda b=base: selecionar_base(b)).pack(side="left", padx=5)

# Botões principais
tk.Button(root, text="Roubar", command=roubar).pack(pady=5)
tk.Button(root, text="Parar", command=parar, fg="red").pack(pady=5)

# Status
status_label = tk.Label(root, text="Selecione andar e base...")
status_label.pack(pady=5)

root.mainloop()
