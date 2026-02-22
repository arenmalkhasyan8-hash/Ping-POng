# Ping-POng
import tkinter as tk
import random

# --- Կարգավորումներ ---
WIDTH = 800
HEIGHT = 400
PADDLE_WIDTH = 10
PADDLE_HEIGHT = 80
BALL_SIZE = 20

root = tk.Tk()
root.title("Ping Pong: AI Levels")

canvas = tk.Canvas(root, width=WIDTH, height=HEIGHT, bg="black")
canvas.pack()

# Փոփոխականներ
score_left = 0
score_right = 0
game_running = False
ai_mode = False
ai_speed = 5
level_buttons = [] # Կոճակները պահելու համար

# Օբյեկտներ
left_paddle = canvas.create_rectangle(20, 160, 20 + PADDLE_WIDTH, 160 + PADDLE_HEIGHT, fill="yellow", state='hidden')
right_paddle = canvas.create_rectangle(WIDTH - 30, 160, WIDTH - 30 + PADDLE_WIDTH, 160 + PADDLE_HEIGHT, fill="white", state='hidden')
ball = canvas.create_oval(WIDTH//2, HEIGHT//2, WIDTH//2 + BALL_SIZE, HEIGHT//2 + BALL_SIZE, fill="white", state='hidden')
score_display = canvas.create_text(WIDTH//2, 30, text="", fill="white", font=("Arial", 30), state='hidden')

# Մենյու
menu_title = canvas.create_text(WIDTH//2, 100, text="PING PONG", fill="white", font=("Arial", 40, "bold"))
menu_opt1 = canvas.create_text(WIDTH//2, 180, text="Սեղմիր '1' AI-ի դեմ խաղալու համար", fill="yellow", font=("Arial", 15))
menu_opt2 = canvas.create_text(WIDTH//2, 220, text="Սեղմիր '2' 2 Player-ի համար", fill="white", font=("Arial", 15))

ball_dx = 5
ball_dy = 5

# --- Ֆունկցիաներ ---

def choose_ai_level(level):
    global ai_speed, level_buttons
    if level == "easy": ai_speed = 3
    elif level == "medium": ai_speed = 5
    elif level == "hard": ai_speed = 9
    
    # Հեռացնել կոճակները
    for btn in level_buttons:
        canvas.delete(btn)
    level_buttons = []
    
    start_game("ai")

def show_ai_levels():
    canvas.itemconfigure(menu_opt1, state='hidden')
    canvas.itemconfigure(menu_opt2, state='hidden')
    
    # Կոճակների ստեղծում
    easy_btn = tk.Button(root, text="Easy", width=15, bg="green", fg="white", command=lambda: choose_ai_level("easy"))
    med_btn = tk.Button(root, text="Medium", width=15, bg="orange", fg="white", command=lambda: choose_ai_level("medium"))
    hard_btn = tk.Button(root, text="Hard", width=15, bg="red", fg="white", command=lambda: choose_ai_level("hard"))

    level_buttons.append(canvas.create_window(WIDTH//2, 200, window=easy_btn))
    level_buttons.append(canvas.create_window(WIDTH//2, 250, window=med_btn))
    level_buttons.append(canvas.create_window(WIDTH//2, 300, window=hard_btn))

def start_game(mode):
    global game_running, ai_mode, score_left, score_right, ball_dx, ball_dy
    ai_mode = (mode == "ai")
    game_running = True
    
    canvas.itemconfigure(menu_title, state='hidden')
    canvas.itemconfigure(menu_opt1, state='hidden')
    canvas.itemconfigure(menu_opt2, state='hidden')
    
    canvas.itemconfigure(left_paddle, state='normal')
    canvas.itemconfigure(right_paddle, state='normal')
    canvas.itemconfigure(ball, state='normal')
    canvas.itemconfigure(score_display, state='normal')
    
    score_left = 0
    score_right = 0
    reset_ball()
    game_loop()

# Կառավարում
def move_left_up(e): 
    if not ai_mode and canvas.coords(left_paddle)[1] > 0: canvas.move(left_paddle, 0, -30)
def move_left_down(e): 
    if not ai_mode and canvas.coords(left_paddle)[3] < HEIGHT: canvas.move(left_paddle, 0, 30)
def move_right_up(e): 
    if canvas.coords(right_paddle)[1] > 0: canvas.move(right_paddle, 0, -30)
def move_right_down(e): 
    if canvas.coords(right_paddle)[3] < HEIGHT: canvas.move(right_paddle, 0, 30)

root.bind("w", move_left_up)
root.bind("s", move_left_down)
root.bind("<Up>", move_right_up)
root.bind("<Down>", move_right_down)
root.bind("1", lambda e: show_ai_levels())
root.bind("2", lambda e: start_game("2p"))

def game_loop():
    global ball_dx, ball_dy, score_left, score_right
    if not game_running: return

    # AI Logic (Ձախ կողմի համար)
    if ai_mode:
        b_pos = canvas.coords(ball)
        lp_pos = canvas.coords(left_paddle)
        ball_center = (b_pos[1] + b_pos[3])/2
        paddle_center = (lp_pos[1] + lp_pos[3])/2
        if paddle_center < ball_center and lp_pos[3] < HEIGHT:
            canvas.move(left_paddle, 0, ai_speed)
        elif paddle_center > ball_center and lp_pos[1] > 0:
            canvas.move(left_paddle, 0, -ai_speed)

    # Գնդակի շարժում
    canvas.move(ball, ball_dx, ball_dy)
    bx1, by1, bx2, by2 = canvas.coords(ball)

    if by1 <= 0 or by2 >= HEIGHT:
        ball_dy *= -1

    # Բախումներ
    ball_bbox = canvas.bbox(ball)
    overlap = canvas.find_overlapping(*ball_bbox)
    if left_paddle in overlap and ball_dx < 0:
        ball_dx = abs(ball_dx) * 1.05
        ball_dy += random.uniform(-1, 1)
    elif right_paddle in overlap and ball_dx > 0:
        ball_dx = -abs(ball_dx) * 1.05
        ball_dy += random.uniform(-1, 1)

    # Միավորներ
    if bx1 <= 0:
        score_right += 1
        reset_ball()
    elif bx2 >= WIDTH:
        score_left += 1
        reset_ball()

    canvas.itemconfig(score_display, text=f"{score_left} : {score_right}")
    root.after(15, game_loop)

def reset_ball():
    global ball_dx, ball_dy
    canvas.coords(ball, WIDTH//2-10, HEIGHT//2-10, WIDTH//2+10, HEIGHT//2+10)
    ball_dx = 5 * random.choice([-1, 1])
    ball_dy = random.uniform(-3, 3)

root.mainloop()
