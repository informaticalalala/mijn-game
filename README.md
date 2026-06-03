import pygame
import sys
import random

pygame.init()
scherm = pygame.display.set_mode((800, 600))

# pygame setup
pygame.init()
screen = pygame.display.set_mode((800, 600))
pygame.display.set_caption("Aim")
clock = pygame.time.Clock()
dt = 0
player_pos = pygame.Vector2(screen.get_width() / 2, screen.get_height() / 2)

running = True
while running:
# in this loop all activities will be repeated

    # limits FPS to 30
    # dt is delta time in seconds since last frame, used for framerate-
    # independent physics.
    dt = clock.tick(240) / 1000

    screen.fill((random.random() * 255,random.random() * 255,random.random() * 255))

    # draw objects
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, (random.random() * 255,random.random() * 255,random.random() * 255), (800 * random.random(),600 * random.random()) , 20)
    pygame.draw.circle(screen, "white", player_pos, 20)


    # flip() the display to put your work on screen
    pygame.display.flip()


    for event in pygame.event.get():
           keys = pygame.key.get_pressed()
    if keys[pygame.K_w]:
        player_pos.y += 250 * dt
    if keys[pygame.K_s]:
        player_pos.y -= 250 * dt
    if keys[pygame.K_a]:
        player_pos.x += 250 * dt
    if keys[pygame.K_d]:
        player_pos.x -= 250 * dt
           
    if event.type == pygame.QUIT:
            running = False
            
pygame.quit()
