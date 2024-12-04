Welcome to the skills-copilot-codespaces-vscode wiki!
import pygame
import random

# Initialize Pygame
pygame.init()

# Screen dimensions
WIDTH, HEIGHT = 800, 600
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Frog and Fox")

# Colors
WHITE = (255, 255, 255)
GREEN = (0, 255, 0)
RED = (255, 0, 0)
YELLOW = (255, 255, 0)

# Game clock
clock = pygame.time.Clock()
FPS = 60

# Game variables
frog_size = 40
fox_size = 50
fly_size = 20
frog_pos = [WIDTH // 2, HEIGHT // 2]
fox_pos = [random.randint(0, WIDTH - fox_size), random.randint(0, HEIGHT - fox_size)]
fly_pos = [random.randint(0, WIDTH - fly_size), random.randint(0, HEIGHT - fly_size)]
frog_speed = 5
fox_speed = 3
score = 0
game_over = False

# Fonts
font = pygame.font.Font(None, 36)

# Game loop
while not game_over:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            game_over = True

    # Movement keys
    keys = pygame.key.get_pressed()
    if keys[pygame.K_LEFT] and frog_pos[0] > 0:
        frog_pos[0] -= frog_speed
    if keys[pygame.K_RIGHT] and frog_pos[0] < WIDTH - frog_size:
        frog_pos[0] += frog_speed
    if keys[pygame.K_UP] and frog_pos[1] > 0:
        frog_pos[1] -= frog_speed
    if keys[pygame.K_DOWN] and frog_pos[1] < HEIGHT - frog_size:
        frog_pos[1] += frog_speed

    # Fox movement (basic AI to follow the frog)
    if fox_pos[0] < frog_pos[0]:
        fox_pos[0] += fox_speed
    elif fox_pos[0] > frog_pos[0]:
        fox_pos[0] -= fox_speed

    if fox_pos[1] < frog_pos[1]:
        fox_pos[1] += fox_speed
    elif fox_pos[1] > frog_pos[1]:
        fox_pos[1] -= fox_speed

    # Check collision with fly
    if abs(frog_pos[0] - fly_pos[0]) < frog_size and abs(frog_pos[1] - fly_pos[1]) < frog_size:
        score += 1
        fly_pos = [random.randint(0, WIDTH - fly_size), random.randint(0, HEIGHT - fly_size)]

    # Check collision with fox
    if abs(frog_pos[0] - fox_pos[0]) < frog_size and abs(frog_pos[1] - fox_pos[1]) < frog_size:
        game_over = True

    # Drawing elements
    screen.fill(WHITE)
    pygame.draw.rect(screen, GREEN, (*frog_pos, frog_size, frog_size))  # Frog
    pygame.draw.rect(screen, RED, (*fox_pos, fox_size, fox_size))      # Fox
    pygame.draw.rect(screen, YELLOW, (*fly_pos, fly_size, fly_size))  # Fly

    # Display score
    score_text = font.render(f"Score: {score}", True, (0, 0, 0))
    screen.blit(score_text, (10, 10))

    # Update the screen
    pygame.display.flip()
    clock.tick(FPS)

# End of game
pygame.quit()
