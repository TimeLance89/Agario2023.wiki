``class Player(pygame.sprite.Sprite):
    def __init__(self, x, y, size, name):
        super().__init__()
        self.name = name
        self.size = size
        self.image = pygame.Surface((size, size), pygame.SRCALPHA)
        pygame.draw.circle(self.image, GREEN, (size // 2, size // 2), size // 2)
        self.rect = self.image.get_rect()
        self.rect.center = (x, y)
        self.speed = 6
        self.points = 0

    def update(self):
        keys = pygame.key.get_pressed()
        if keys[pygame.K_UP]:
            self.rect.y -= self.speed
        if keys[pygame.K_DOWN]:
            self.rect.y += self.speed
        if keys[pygame.K_LEFT]:
            self.rect.x -= self.speed
        if keys[pygame.K_RIGHT]:
            self.rect.x += self.speed

        self.rect.clamp_ip(pygame.Rect(0, 0, WORLD_WIDTH, WORLD_HEIGHT))

    def grow(self, growth):
        self.points += growth
        self.size += growth
        self.image = pygame.Surface((self.size, self.size), pygame.SRCALPHA)
        pygame.draw.circle(self.image, GREEN, (self.size // 2, self.size // 2), self.size // 2)
        old_center = self.rect.center
        self.rect = self.image.get_rect()
        self.rect.center = old_center



    def respawn(self):
        self.rect.center = (random.randint(100, WORLD_WIDTH - 100), random.randint(100, WORLD_HEIGHT - 100))
        self.points = 0
        self.size = 20
        self.image = pygame.Surface((self.size, self.size), pygame.SRCALPHA)
        pygame.draw.circle(self.image, GREEN, (self.size // 2, self.size // 2), self.size // 2)
        old_center = self.rect.center
        self.rect = self.image.get_rect()
        self.rect.center = old_center
        self.speed = 3

def update_scoreboard(player, ai_players, font, screen, game_time):
    all_players = [player] + list(ai_players)
    sorted_players = sorted(all_players, key=lambda p: p.points, reverse=True)

    # Limit the number of displayed players to the top 5
    sorted_players = sorted_players[:5]

    BLACK = (0, 0, 0)
    screen_width = screen.get_width()

    # Render and display game time
    game_time_text = font.render(f"Playtime: {game_time:.0f} s", True, BLACK)
    game_time_rect = game_time_text.get_rect(topleft=(10, 10))
    screen.blit(game_time_text, game_time_rect)

    # Render and display player points
    player_points_text = font.render(f"Points: {player.points}", True, BLACK)
    player_points_rect = player_points_text.get_rect(topleft=(10, game_time_rect.bottom + 10))
    screen.blit(player_points_text, player_points_rect)

    for i, sorted_player in enumerate(sorted_players, 1):
        player_name = sorted_player.name if hasattr(sorted_player, "name") else "Player"
        points_text = font.render(f"{i}. {player_name}: {sorted_player.points}", True, BLACK)
        points_rect = points_text.get_rect(topleft=(10, player_points_rect.bottom + 40 * i))
        points_rect.right = screen_width - 10
        screen.blit(points_text, points_rect)``