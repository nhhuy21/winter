import math
import random
import numpy as np
import pygame

W, H = 540, 480
HORIZON = 270          # mặt hồ bắt đầu
SHORE = 400            # bờ tuyết bắt đầu
FPS = 30
random.seed(7)


def to_surface(img):
    """Mảng numpy (cao, rộng, 3) -> Surface"""
    return pygame.surfarray.make_surface(img.clip(0, 255).astype(np.uint8).swapaxes(0, 1))


def make_sky():
    t = np.linspace(0, 1, HORIZON)[:, None, None]
    top, bottom = np.array([28, 16, 58]), np.array([10, 30, 45])
    return to_surface(np.repeat(top * (1 - t) + bottom * t, W, axis=1))


def aurora(t):
    """Cực quang: các dải sáng lượn sóng, có sọc dọc"""
    w, h = 180, 90
    x = np.linspace(0, 1, w)[None, :]
    y = np.linspace(0, 1, h)[:, None]
    img = np.zeros((h, w, 3))
    for base, amp, speed, color in [
        (0.80, 0.07, 0.60, (40, 190, 130)),
        (0.62, 0.10, -0.45, (50, 120, 140)),
        (0.45, 0.09, 0.30, (100, 60, 160)),
    ]:
        edge = base + amp * np.sin(x * 7 + t * speed) + 0.03 * np.sin(x * 17 - t)
        d = edge - y                                   # > 0: phía trên mép dải
        glow = np.where(d > 0, np.exp(-d / 0.22), np.exp(d / 0.025))
        rays = 0.75 + 0.25 * np.sin(x * 190 + np.sin(x * 23 + t * speed) * 2)
        img += (glow * rays)[..., None] * color
    return pygame.transform.smoothscale(to_surface(img * 0.65), (W, HORIZON))


def mountain(surf, cx, top, half):
    """Núi bo tròn: thân tối, đỉnh phủ tuyết"""
    xs = [cx - half + i * half / 20 for i in range(41)]

    def y_at(x, peak):
        u = (x - cx) / half
        return HORIZON - (HORIZON - peak) * math.exp(-4 * u * u) * (1 - u ** 4)

    outline = [(x, y_at(x, top)) for x in xs]
    pygame.draw.polygon(surf, (215, 222, 248), outline)
    # nửa bên phải tối hơn để tạo khối
    pygame.draw.polygon(surf, (150, 165, 212), outline[20:] + [(cx, HORIZON)])
    rock = [(x, y_at(x, top + (HORIZON - top) * 0.45) + 5 * math.sin(x / 11))
            for x in xs]
    rock = [(x, min(HORIZON, max(y, y_at(x, top)))) for x, y in rock]
    pygame.draw.polygon(surf, (34, 38, 74), rock + [(cx + half, HORIZON), (cx - half, HORIZON)])


def pine(surf, x, base, height, color):
    for i in range(5):
        y = base - height + i * height * 0.17
        half = height * (0.07 + i * 0.045)
        pygame.draw.polygon(surf, color, [(x, y), (x - half, y + height * 0.3),
                                          (x + half, y + height * 0.3)])


def make_land():
    """Lớp núi và rừng thông (nền trong suốt)"""
    land = pygame.Surface((W, HORIZON), pygame.SRCALPHA)
    for cx, top, half in [(60, 150, 150), (470, 80, 170), (300, 205, 75),
                          (170, 215, 120), (390, 220, 110)]:
        mountain(land, cx, top, half)
    for x in range(0, W + 6, 6):
        pine(land, x, HORIZON + 2, random.randint(10, 26), (12, 16, 34))
    return land


def draw_shore(screen):
    pts = [(x, SHORE + 8 * math.sin(x / 70) + 4 * math.sin(x / 23))
           for x in range(0, W + 10, 10)]
    pygame.draw.polygon(screen, (170, 185, 232), pts + [(W, H), (0, H)])
    low = [(x, y + 28) for x, y in pts]
    pygame.draw.polygon(screen, (140, 155, 208), low + [(W, H), (0, H)])
    for x, h in [(15, 120), (55, 75), (500, 90), (530, 130)]:
        pine(screen, x, SHORE + 30, h, (10, 14, 30))


def draw_tent(screen, x, y):
    pygame.draw.polygon(screen, (225, 125, 50), [(x - 32, y), (x, y - 40), (x + 32, y)])
    pygame.draw.polygon(screen, (170, 80, 35), [(x, y - 40), (x + 32, y), (x + 12, y)])
    pygame.draw.polygon(screen, (255, 215, 120), [(x - 12, y), (x, y - 24), (x + 10, y)])


def make_halo():
    halo = pygame.Surface((120, 120))
    for r in range(60, 0, -3):
        k = (1 - r / 60) ** 2
        pygame.draw.circle(halo, (int(200 * k), int(110 * k), int(40 * k)), (60, 60), r)
    return halo


def draw_fire(screen, halo, x, y, t):
    screen.blit(halo, (x - 60, y - 70), special_flags=pygame.BLEND_ADD)
    pygame.draw.line(screen, (80, 45, 30), (x - 12, y), (x + 12, y - 5), 4)
    pygame.draw.line(screen, (80, 45, 30), (x - 12, y - 5), (x + 12, y), 4)
    flick = math.sin(t * 13) * 3 + math.sin(t * 7) * 2
    for half, h, color in [(9, 24, (255, 120, 30)), (5, 16, (255, 200, 70))]:
        pygame.draw.polygon(screen, color, [(x - half, y - 4), (x + flick, y - h - flick),
                                            (x + half, y - 4)])


def main():
    pygame.init()
    screen = pygame.display.set_mode((W, H))
    pygame.display.set_caption("Northern Lights")
    clock = pygame.time.Clock()

    sky, land, halo = make_sky(), make_land(), make_halo()
    stars = [(random.randrange(W), random.randrange(200), random.random() * 6)
             for _ in range(130)]
    snow = [[random.uniform(0, W), random.uniform(0, H), random.uniform(0.6, 2.2)]
            for _ in range(160)]
    meteor = None
    frame = 0
    running = True

    while running:
        for e in pygame.event.get():
            if e.type == pygame.QUIT:
                running = False
        t = frame / FPS

        # 1. trời + cực quang + sao
        screen.blit(sky, (0, 0))
        screen.blit(aurora(t), (0, 0), special_flags=pygame.BLEND_ADD)
        for x, y, p in stars:
            v = int(170 + 80 * math.sin(t * 2 + p))
            pygame.draw.circle(screen, (v, v, 255), (x, y), 1)

        # 2. sao băng
        if meteor is None and random.random() < 0.01:
            meteor = [random.uniform(100, W), random.uniform(10, 80), 0]
        if meteor:
            mx, my, age = meteor
            pygame.draw.line(screen, (230, 240, 255), (mx, my), (mx + 40, my - 16), 2)
            meteor = [mx - 10, my + 4, age + 1] if age < 20 else None

        # 3. núi
        screen.blit(land, (0, 0))

        # 4. mặt hồ phản chiếu, gợn sóng từng dải
        mirror = pygame.transform.flip(screen.subsurface((0, 0, W, HORIZON)), False, True)
        mirror.fill((110, 120, 150), special_flags=pygame.BLEND_MULT)
        for y in range(0, H - HORIZON, 3):
            shift = math.sin(y * 0.25 + t * 3) * (1 + y * 0.03)
            screen.blit(mirror, (shift, HORIZON + y), (0, y, W, 3))

        # 5. bờ tuyết, lều, lửa trại
        draw_shore(screen)
        draw_tent(screen, 400, 438)
        draw_fire(screen, halo, 325, 442, t)

        # 6. tuyết rơi
        for f in snow:
            f[1] += f[2]
            f[0] += math.sin(t + f[2] * 5) * 0.4
            if f[1] > H:
                f[0], f[1] = random.uniform(0, W), -5
            pygame.draw.circle(screen, (235, 240, 255), (int(f[0]), int(f[1])),
                               2 if f[2] > 1.5 else 1)

        pygame.display.flip()
        clock.tick(FPS)
        frame += 1

    pygame.quit()


if __name__ == "__main__":
    main()
