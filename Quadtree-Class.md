class Quadtree:
    def __init__(self, level, bounds):
        self.level = level
        self.bounds = bounds
        self.objects = []
        self.nodes = []

    def clear(self):
        self.objects.clear()
        for node in self.nodes:
            node.clear()
        self.nodes.clear()

    def split(self):
        sub_width = self.bounds.width / 2
        sub_height = self.bounds.height / 2
        x, y = self.bounds.topleft
        self.nodes = [
            Quadtree(self.level + 1, pygame.Rect(x, y, sub_width, sub_height)),
            Quadtree(self.level + 1, pygame.Rect(x + sub_width, y, sub_width, sub_height)),
            Quadtree(self.level + 1, pygame.Rect(x, y + sub_height, sub_width, sub_height)),
            Quadtree(self.level + 1, pygame.Rect(x + sub_width, y + sub_height, sub_width, sub_height)),
        ]

    def get_index(self, sprite):
        rect = sprite.rect
        index = -1
        vertical_midpoint = self.bounds.left + self.bounds.width / 2
        horizontal_midpoint = self.bounds.top + self.bounds.height / 2

        top_quadrant = rect.top < horizontal_midpoint and rect.bottom < horizontal_midpoint
        bottom_quadrant = rect.top > horizontal_midpoint

        if rect.left < vertical_midpoint and rect.right < vertical_midpoint:
            if top_quadrant:
                index = 0
            elif bottom_quadrant:
                index = 2
        elif rect.left > vertical_midpoint:
            if top_quadrant:
                index = 1
            elif bottom_quadrant:
                index = 3

        return index


    def insert(self, sprite):
        if self.nodes:
            index = self.get_index(sprite.rect)
            if index != -1:
                self.nodes[index].insert(sprite)
                return

        self.objects.append(sprite)

        if len(self.objects) > 10 and self.level < 5:
            if not self.nodes:
                self.split()

            i = 0
            while i < len(self.objects):
                index = self.get_index(self.objects[i].rect)
                if index != -1:
                    self.nodes[index].insert(self.objects.pop(i))
                else:
                    i += 1

    def retrieve(self, return_objects, rect):
        index = self.get_index(rect)
        if index != -1 and self.nodes:
            return_objects = self.nodes[index].retrieve(return_objects, rect)

        return_objects.extend(self.objects)
        return return_objects
