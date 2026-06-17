# Programming-Funadamneta[snake.c](https://github.com/user-attachments/files/29027261/snake.c)
ls-Project[SnakeGame_Presentation.pptx](https://github.com/user-attachments/files/29027240/SnakeGame_Presentation.pptx)
/*
 ============================================================
   SNAKE GAME - Written in C for Dev-C++
   Controls: W = Up, S = Down, A = Left, D = Right, X = Quit
 ============================================================
*/

#include <stdio.h>
#include <stdlib.h>
#include <conio.h>
#include <windows.h>
#include <time.h>

/* -- Board dimensions -- */
#define WIDTH  40
#define HEIGHT 20
#define MAX_TAIL 200

/* -- Directions -- */
#define STOP  0
#define LEFT  1
#define RIGHT 2
#define UP    3
#define DOWN  4

/* -- Game state -- */
int gameOver;
int score;
int dir;

/* -- Snake head -- */
int headX, headY;

/* -- Snake tail -- */
int tailX[MAX_TAIL], tailY[MAX_TAIL];
int nTail;

/* -- Fruit -- */
int fruitX, fruitY;

/* Move console cursor to (col, row) */
void gotoxy(int col, int row) {
    COORD pos;
    pos.X = col;
    pos.Y = row;
    SetConsoleCursorPosition(GetStdHandle(STD_OUTPUT_HANDLE), pos);
}

/* Hide the blinking cursor */
void hideCursor(void) {
    CONSOLE_CURSOR_INFO ci;
    ci.dwSize   = 1;
    ci.bVisible = FALSE;
    SetConsoleCursorInfo(GetStdHandle(STD_OUTPUT_HANDLE), &ci);
}

/* Spawn fruit at a random position */
void spawnFruit(void) {
    fruitX = rand() % (WIDTH  - 2) + 1;
    fruitY = rand() % (HEIGHT - 2) + 1;
}

/* Initialise / reset all game variables */
void setup(void) {
    gameOver = 0;
    dir      = STOP;
    headX    = WIDTH  / 2;
    headY    = HEIGHT / 2;
    score    = 0;
    nTail    = 0;
    spawnFruit();
}

/* Draw one complete frame */
void draw(void) {
    int i, j, k, printed;
    gotoxy(0, 0);

    /* Top border */
    printf("+");
    for (i = 0; i < WIDTH; i++) printf("-");
    printf("+\n");

    /* Rows */
    for (i = 0; i < HEIGHT; i++) {
        for (j = 0; j <= WIDTH + 1; j++) {
            if (j == 0 || j == WIDTH + 1) {
                printf("|");
            } else {
                printed = 0;

                /* Snake head */
                if (j - 1 == headX && i == headY) {
                    printf("O"); printed = 1;
                }
                /* Fruit */
                if (!printed && j - 1 == fruitX && i == fruitY) {
                    printf("*"); printed = 1;
                }
                /* Tail segments */
                if (!printed) {
                    for (k = 0; k < nTail; k++) {
                        if (tailX[k] == j - 1 && tailY[k] == i) {
                            printf("o"); printed = 1; break;
                        }
                    }
                }
                if (!printed) printf(" ");
            }
        }
        printf("\n");
    }

    /* Bottom border */
    printf("+");
    for (i = 0; i < WIDTH; i++) printf("-");
    printf("+\n");

    /* HUD */
    printf("  Score: %d       \n", score);
    printf("  W/A/S/D = Move   X = Quit\n");
}

/* Read keyboard (non-blocking) */
void handleInput(void) {
    if (_kbhit()) {
        char key = (char)_getch();
        switch (key) {
            case 'a': case 'A': if (dir != RIGHT) dir = LEFT;  break;
            case 'd': case 'D': if (dir != LEFT)  dir = RIGHT; break;
            case 'w': case 'W': if (dir != DOWN)  dir = UP;    break;
            case 's': case 'S': if (dir != UP)    dir = DOWN;  break;
            case 'x': case 'X': gameOver = 1;                  break;
        }
    }
}

/* Update game state for one tick */
void logic(void) {
    int i, prevX, prevY, prev2X, prev2Y;

    if (dir == STOP) return;

    /* Shift tail */
    prevX = tailX[0]; prevY = tailY[0];
    tailX[0] = headX; tailY[0] = headY;
    for (i = 1; i < nTail; i++) {
        prev2X = tailX[i]; prev2Y = tailY[i];
        tailX[i] = prevX;  tailY[i] = prevY;
        prevX = prev2X;    prevY = prev2Y;
    }

    /* Move head */
    switch (dir) {
        case LEFT:  headX--; break;
        case RIGHT: headX++; break;
        case UP:    headY--; break;
        case DOWN:  headY++; break;
    }

    /* Wall collision */
    if (headX < 0 || headX >= WIDTH || headY < 0 || headY >= HEIGHT)
        gameOver = 1;

    /* Self collision */
    for (i = 0; i < nTail; i++)
        if (tailX[i] == headX && tailY[i] == headY)
            gameOver = 1;

    /* Eat fruit */
    if (headX == fruitX && headY == fruitY) {
        score += 10;
        nTail++;
        spawnFruit();
    }
}

/* Welcome screen */
void welcomeScreen(void) {
    system("cls");
    printf("\n");
    printf("  ==========================================\n");
    printf("  ||        S N A K E   G A M E         ||\n");
    printf("  ||         Console Edition (C)         ||\n");
    printf("  ==========================================\n\n");
    printf("  HOW TO PLAY\n");
    printf("  -----------\n");
    printf("  W  -  Move Up\n");
    printf("  S  -  Move Down\n");
    printf("  A  -  Move Left\n");
    printf("  D  -  Move Right\n");
    printf("  X  -  Quit\n\n");
    printf("  Eat  *  to grow and score points.\n");
    printf("  Avoid the walls and your own tail!\n\n");
    printf("  Press any key to start ...\n");
    _getch();
}

/* Game-over screen */
void gameOverScreen(void) {
    gotoxy(0, HEIGHT + 4);
    printf("\n");
    printf("  ==========================================\n");
    printf("  ||          G A M E   O V E R         ||\n");
    printf("  ==========================================\n");
    printf("  Final Score : %d\n\n", score);
    printf("  Press R to play again, or any key to exit.\n");
}

/* Main entry point */
int main(void) {
    char choice;
    srand((unsigned int)time(NULL));
    hideCursor();

    do {
        welcomeScreen();
        system("cls");
        setup();

        while (!gameOver) {
            draw();
            handleInput();
            logic();
            Sleep(100);
        }

        gameOverScreen();
        choice = _getch();

    } while (choice == 'r' || choice == 'R');

    system("cls");
    printf("\n  Thanks for playing!  Final Score: %d\n\n", score);
    return 0;
}
