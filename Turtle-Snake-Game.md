# Description
The Turtle Snake Game is an engaging and interactive game developed using the Turtle module in Python 3. This project not only showcases the fundamental principles of Python programming but also incorporates the core concepts of object-oriented programming (OOP), specifically concepts like inheritance.

# Tools Used 
* Frameworks and Modules: Turtle
* Programming Language: Python 3

# Code 
1. main.py
```Python
from turtle import Screen
import time
from food import Food
from snake import Snake
from score import Score_Tracker

COLORS_LST = ['red', 'purple', 'violet', 'pink']
screen = Screen()
screen.tracer(0)
screen.setup(width=700, height=700)
screen.bgcolor('white')
screen.title('My snake Game')


snake = Snake()
food = Food()
score_tracker1 = Score_Tracker()
screen.listen()
screen.onkey(key='Up', fun=snake.up)
screen.onkey(key='Down', fun=snake.down)
screen.onkey(key='Left', fun=snake.left)
screen.onkey(key='Right', fun=snake.right)

repeat_the_game = True
a = 1


def a_determinator():  # a determinator is to used to skip some steps while changing colour.
    global a
    if a < 3:
        a += 1
        return a
    else:
        a = 1
        return a


while repeat_the_game:
    game_is_on = True

    while game_is_on:
        screen.update()
        time.sleep(0.09)
        snake.move()
        if snake.head.distance(food) < 15:
            food.refresh()
            snake.extend()

            for name in snake.name_lst:
                name.color(COLORS_LST[a_determinator() - 1])
            score_tracker1.update_score()
            score_tracker1.increase_score()
            print("nom, nom ,nom")

        x_co = snake.head.xcor()
        y_co = snake.head.ycor()

        if x_co > 340 or x_co < -340 or y_co > 340 or y_co < -340:
            score_tracker1.reset()
            snake.reset()
            screen.update()
            game_is_on = False

        for name in snake.name_lst[1:]:
            if snake.head.distance(name) < 10:
                score_tracker1.reset()
                snake.reset()
                screen.update()
                game_is_on = False

screen.exitonclick()
```
2. snake.py
```Python
from turtle import Turtle

DISTANCE = 20
UP = 90
DOWN = 270
RIGHT = 0
LEFT = 180

POSITIONS = [(-20, 0), (0, 0), (20, 0)]
COLORS_LST = ['red', 'purple', 'violet', 'pink', 'SkyBlue', 'tomato', 'gold', 'chartreuse', 'cyan', 'DarkMagenta', 'DarkCyan', 'DarkOrchid1', 'DeepPink1', 'DarkOrange1', 'coral2']


class Snake:  # (Disco_colors)

    def __init__(self):
        # super().__init__()
        self.name_lst = []
        self.create_snake()
        self.move()
        self.head = self.name_lst[0]

    def create_snake(self):
        for position in POSITIONS:
            self.add_name(position)

    def move(self):
        for position_number in range((len(self.name_lst) - 1), 0, -1):
            new_x = self.name_lst[position_number - 1].xcor()
            new_y = self.name_lst[position_number - 1].ycor()
            self.name_lst[position_number].goto(new_x, new_y)
            # self.name_lst[position_number].color(COLORS_LST[self.b])
            # self.disco_colors()
        self.name_lst[0].forward(DISTANCE)

    def add_name(self, position):
        name = Turtle()
        name.penup()
        name.turtlesize(1)
        name.shape('square')
        name.setpos(position)
        self.name_lst.append(name)

    def extend(self):
        self.add_name(self.name_lst[-1].pos())

    def up(self):
        if self.head.heading() != DOWN:
            self.head.setheading(90)

    def down(self):
        if self.head.heading() != UP:
            self.head.setheading(270)

    def right(self):
        if self.head.heading() != LEFT:
            self.head.setheading(0)

    def left(self):
        if self.head.heading() != RIGHT:
            self.head.setheading(180)

    def reset(self):
        for name in self.name_lst:
            name.goto(350, 350)
        self.name_lst.clear()
        self.create_snake()
        self.head = self.name_lst[0]

```
3. score.py
```Python
from turtle import Turtle


class Score_Tracker(Turtle):
    def __init__(self):
        super().__init__()
        self.score = 0
        self.penup()
        self.goto(0, 310)
        self.hideturtle()
        with open("high_score.txt") as data:
            self.highscore = int(data.read())

    def update_score(self):
        self.clear()
        self.write(arg=f"Score: {self.score} High score: {self.highscore}", align='Center',
                   font=('Arial', 20, 'normal'))

    def increase_score(self):
        self.score = self.score + 1
        self.clear()
        self.update_score()

    # def end_game(self):
    #     self.goto(0, 0)
    #     self.write(arg="GAME OVER", align='Center', font=('Arial', 30, 'normal'))

    def reset(self):
        if self.score > self.highscore:
            self.highscore = self.score
            with open("high_score.txt", mode="w") as data:
                data.write(f"{self.highscore}")
        self.score = 0
        self.update_score()
```
4. food.py
```Python
from turtle import Turtle
import random

COLORS_LST = ['red', 'purple', 'violet', 'pink', 'SkyBlue', 'tomato', 'gold', 'chartreuse', 'cyan', 'DarkMagenta',
              'DarkCyan', 'DarkOrchid1', 'DeepPink1', 'DarkOrange1', 'coral2']

a = 1


def a_determinator():
    global a
    if a < 14:
        a += 1
        return a
    else:
        a = 1
        return a


class Food(Turtle):
    def __init__(self):
        super().__init__()
        self.shape('circle')
        self.penup()
        self.shapesize(stretch_wid=0.5, stretch_len=0.5)
        self.speed('fastest')

    def refresh(self):
        random_x = random.randint(-330, 330)
        random_y = random.randint(-330, 330)
        self.goto(random_x, random_y)
        self.color(COLORS_LST[a_determinator()])
```
5. highscore.txt
```
21
```


