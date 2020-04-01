```python
#--coding:utf-8--

import pygame
import pygame.freetype

from pygame.locals import *

maps=[
    (140,467,31,34),
    (257,422,61,89),
    (192,451,65,58),
    (130,450,62,61),
    (96,451,32,60),
    (64,447,32,64),
    (32,448,32,63),
    (0,450,30,60),
    (320,287,127,130),
    (227,273,27,80),
    (254,273,31,79),
    (256,354,31,62),
    (223,354,34,63),
    (159,388,64,60),
    (96,395,60,53),
    (0,388,95,60),
    (107,289,103,88),
    (4,292,89,89),
    (68,224,86,60),
    (0,238,60,46),
    (161,173,88,81),
    (257,195,33,63),
    (354,157,91,131),
    (320,131,32,93),
    (292,132,27,92),
    (256,133,34,56),
    (450,95,32,66),
    (354,64,91,92),
    (321,69,31,57),
    (290,100,30,28),
    (289,67,31,30),
    (257,134,32,51),
    (257,73,31,54),
    (226,99,30,61),
    (192,128,34,34),
    (195,100,27,26),
    (163,133,28,28),
    (157,93,38,39),
    (0,97,160,127),
    (0,63,41,65),
    (447,0,64,96),
    (416,0,33,53),
    (353,6,59,59),
    (256,0,97,63),
    (222,0,36,48),
    (193,13,30,88),
    (129,33,61,63),
    (131,0,44,32),
    (64,0,65,98),
    (32,0,34,56),
    (0,0,31,62)]
    
def loadmapRes():
    objs=[]
    img = pygame.image.load('map.png').convert_alpha()
    for rect in maps:
        objs.append(img.subsurface(rect))
    return objs


class MySprite(pygame.sprite.Sprite):
    def __init__(self, target):
        pygame.sprite.Sprite.__init__(self)
        self.target_surface = target
        self.image = None
        self.master_image = None
        self.rect = None
        self.topleft = 0,0
        self.frame = 0
        self.old_frame = -1
        self.frame_width = 1
        self.frame_height = 1
        self.first_frame = 0
        self.last_frame = 0
        self.columns = 1
        self.last_time = 0
        self.images=[]
        self.isMoving = False

    def load(self, filename, width, height, columns):
        self.master_image = pygame.image.load(filename).convert_alpha()
        self.frame_width = 64
        self.frame_height = 64
        self.rect = 0,0,self.frame_width,self.frame_height

        for y in range(0,4):
            for x in range(0,4):
                rect = ( self.frame_width*x, self.frame_height*y, self.frame_width, self.frame_height )
                self.images.append(self.master_image.subsurface(rect))
        self.frame =0
        self.rect = pygame.Rect(100, 100, self.frame_width, self.frame_height)

    def update(self, events,dt):

        #self.rect = self.rect.move(10,100)

        if self.frame<16:
            self.image = self.images[self.frame]
            self.frame += 1
        else:
            self.frame = 0

        for event in events:
            if event.type == pygame.MOUSEBUTTONDOWN:
                if event.button == 1: # 点击鼠标左键
                    if self.rect.collidepoint(event.pos):
                        # if the player clicked the button, the action is invoked\
                        self.isMoving = True
                        #self.select(True)
                    else:
                        #self.select(False)   
                        self.isMoving = False 
                if event.button == 3: # 点击鼠标右键  
                    #self.select(False)   
                    self.isMoving = False      
        
        if self.isMoving:
            position = pygame.mouse.get_pos() # 更新圆心位置为鼠标当前位置
            self.move(position[0],position[1])

        
    def move(self,x,y):
        self.rect.top = y
        self.rect.left = x


class MySprite2(pygame.sprite.Sprite):
    def __init__(self, target,img):
        pygame.sprite.Sprite.__init__(self)
        self.target_surface = target
        self.image = img
        self.image2 = img.copy()
        self.image3 = img
        pygame.draw.rect(self.image2,(255,0,255),img.get_rect(),2)
        self.rect = img.get_rect()
        self.isMoving = False
        
    def select(self,isSelected):
        if isSelected:
            self.image = self.image2
        else: 
            self.image = self.image3 

    def update(self, events,dt):
        
        for event in events:
            if event.type == pygame.MOUSEBUTTONDOWN:
                if event.button == 1: # 点击鼠标左键
                    if self.rect.collidepoint(event.pos):
                        # if the player clicked the button, the action is invoked\
                        self.isMoving = True
                        self.select(True)
                    else:
                        self.select(False)   
                        self.isMoving = False 
                if event.button == 3: # 点击鼠标右键  
                    self.select(False)   
                    self.isMoving = False      
        
        if self.isMoving:
            position = pygame.mouse.get_pos() # 更新圆心位置为鼠标当前位置
            self.move(position[0],position[1])
        
    def move(self,x,y):
        self.rect.top = y
        self.rect.left = x
          

def myfill(dist,scr):

    xstep = int((dist.get_rect().right) / (scr.get_rect().right))
    ystep = int((dist.get_rect().bottom)/ (scr.get_rect().bottom))

    for y in range(0,ystep+1):
        for x in range(0,xstep+1):
            dist.blit(scr, (x*int(scr.get_rect().right), y*int(scr.get_rect().bottom)))



pygame.init()
pygame.freetype.init()
font = pygame.freetype.Font('FZXBSK.TTF', 26)


screen = pygame.display.set_mode((800,600),0,32)

bg = pygame.Surface((800,600))

pygame.display.set_caption("test")

framerate = pygame.time.Clock()


cat = MySprite(screen)
cat.load("boom.png", 256, 256, 1)



group = pygame.sprite.Group()

imgx = loadmapRes()
index = 0
bg.fill((0,150,0))
myfill(bg,imgx[0])
pygame.key.set_repeat(0)


g_objs=[]
obj = MySprite2(screen,imgx[14])
g_objs.append(obj)
group.add(obj)
obj = MySprite2(screen,imgx[13])
obj.move(300,100)
g_objs.append(obj)
group.add(obj)


group.add(cat)

while True:
    framerate.tick(33)
    
    ticks = pygame.time.get_ticks()
    events = pygame.event.get()
    for event in events:
        if event.type == pygame.QUIT:
            pygame.quit()
            exit()
    key = pygame.key.get_pressed()
    if key[pygame.K_ESCAPE]:
        exit()
    if  key[pygame.K_LEFTBRACKET]:
        
        if index < len(imgx)-1:
            index+=1
    if key[pygame.K_RIGHTBRACKET]:
        
        if index > 0:
            index-=1        
    
    screen.blit(bg, (0,0))
    screen.blit(imgx[index], (200,200))

    #print(index)
    
    group.update(events,0)
    group.draw(screen)
    font.render_to(screen, (0, 0), u'当前FPS:'+str(framerate.get_fps()), (255, 0, 0), size=32)

    pygame.display.update()
```