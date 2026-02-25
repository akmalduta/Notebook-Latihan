import tkinter as tk
import math

# --- 1. Global States ---
is_degrees = True
last_answer = "0"  # This will hold our memory!

def toggle_mode():
    global is_degrees
    is_degrees = not is_degrees
    mode_btn.config(text="DEG" if is_degrees else "RAD")

def custom_sin(x):
    return math.sin(math.radians(x)) if is_degrees else math.sin(x)

def custom_cos(x):
    return math.cos(math.radians(x)) if is_degrees else math.cos(x)

def custom_tan(x):
    return math.tan(math.radians(x)) if is_degrees else math.tan(x)


# --- 2. Button Logic ---

def button_click(item):
    display.insert(tk.END, str(item))

def button_clear():
    display.delete(0, tk.END)
    operation_var.set("")  # Clears the history screen too!

def button_ans():
    """Inserts the last saved answer into the screen."""
    display.insert(tk.END, last_answer)

def button_equal():
    global last_answer  # We need to tell Python we are updating the global variable
    try:
        human_expr = display.get()
        
        expr = human_expr.replace('^', '**')
        expr = expr.replace('pi', str(math.pi))
        expr = expr.replace('sin(', 'custom_sin(')
        expr = expr.replace('cos(', 'custom_cos(')
        expr = expr.replace('tan(', 'custom_tan(')
        expr = expr.replace('sqrt(', 'math.sqrt(')
        
        result = str(round(eval(expr), 8))
        
        # 1. Push the math problem up to the history screen
        operation_var.set(human_expr + " =")
        
        # 2. Put the new answer on the main screen
        display.delete(0, tk.END)
        display.insert(0, result)
        
        # 3. Save the answer into memory for the ANS button
        last_answer = result
        
    except Exception:
        operation_var.set("Error in expression")
        display.delete(0, tk.END)
        display.insert(0, "Error")


# --- 3. Building the Window ---

root = tk.Tk()
root.title("My Scientific Calculator")
root.geometry("450x650") # Made slightly taller for the new screen size
root.configure(bg="#f0f0f0")


# --- 4. The New Two-Tier Display Screen ---

# Create a "container" frame with a sunken border to look like an LCD screen
screen_frame = tk.Frame(root, bg="white", bd=10, relief="sunken")
screen_frame.grid(row=0, column=0, columnspan=5, sticky="nsew", padx=10, pady=10)

# Top row of the LCD: A Label for history (gray text, smaller font)
operation_var = tk.StringVar()
operation_label = tk.Label(screen_frame, textvariable=operation_var, font=('Helvetica', 14), bg="white", fg="gray", anchor="e")
operation_label.pack(side="top", fill="x")

# Bottom row of the LCD: Our standard Entry box (removed its native border so it blends in)
display = tk.Entry(screen_frame, font=('Helvetica', 28, 'bold'), bg="white", fg="black", insertbackground="black", bd=0, highlightthickness=0, justify="right")
display.pack(side="bottom", fill="x", pady=(5,0))


# --- 5. The Buttons Layout ---

button_layout = [
    ('C', 1, 1), ('(', 1, 2), (')', 1, 3), ('^', 1, 4),
    ('sin(', 2, 0), ('7', 2, 1), ('8', 2, 2), ('9', 2, 3), ('/', 2, 4),
    ('cos(', 3, 0), ('4', 3, 1), ('5', 3, 2), ('6', 3, 3), ('*', 3, 4),
    ('tan(', 4, 0), ('1', 4, 1), ('2', 4, 2), ('3', 4, 3), ('-', 4, 4),
    ('sqrt(', 5, 0), ('pi', 5, 1), ('0', 5, 2), ('.', 5, 3), ('+', 5, 4)
]

# Mode Toggle Button (Top Left)
mode_btn = tk.Button(root, text="DEG", font=('Helvetica', 14, 'bold'), command=toggle_mode)
mode_btn.grid(row=1, column=0, sticky="nsew", padx=3, pady=3)

# New ANS Button (Bottom Left)
ans_btn = tk.Button(root, text="ANS", font=('Helvetica', 14, 'bold'), command=button_ans)
ans_btn.grid(row=6, column=0, sticky="nsew", padx=3, pady=3)

# Equals Button (Now spans 4 columns instead of 5 to make room for ANS)
eq_btn = tk.Button(root, text="=", font=('Helvetica', 14, 'bold'), command=button_equal)
eq_btn.grid(row=6, column=1, columnspan=4, sticky="nsew", padx=3, pady=3)

# Build the rest of the standard grid
for (text, row, col) in button_layout:
    if text == 'C':
        btn = tk.Button(root, text=text, font=('Helvetica', 14, 'bold'), command=button_clear)
    else:
        btn = tk.Button(root, text=text, font=('Helvetica', 14, 'bold'), command=lambda t=text: button_click(t))
    btn.grid(row=row, column=col, sticky="nsew", padx=3, pady=3)

for i in range(7):
    root.grid_rowconfigure(i, weight=1)
for i in range(5):
    root.grid_columnconfigure(i, weight=1)


# --- 6. Keyboard Support ---

def handle_keypress(event):
    valid_keys = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9', '+', '-', '*', '/', '(', ')', '^', '.']
    
    if event.char in valid_keys:
        button_click(event.char)
        return "break"
    elif event.keysym == 'Return' or event.char == '=':
        button_equal()
        return "break"
    elif event.char.lower() == 'c' or event.keysym == 'Escape':
        button_clear()
        return "break"
    # I mapped the 'a' key on your keyboard to instantly trigger the ANS button!
    elif event.char.lower() == 'a': 
        button_ans()
        return "break"
    elif event.keysym == 'BackSpace':
        current = display.get()
        display.delete(0, tk.END)
        display.insert(0, current[:-1])
        return "break"
    return "break"

root.bind('<Key>', handle_keypress)
display.bind('<Key>', handle_keypress)

# --- 7. Run the App ---
root.mainloop()