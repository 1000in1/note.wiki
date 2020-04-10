简单例子
---

```c++
# include <stdlib.h>
# include <GL/glut.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

/* 定义GLUT的reshape函数，w、h分别是当前窗口的宽和高*/
void reshape (int w, int h)
{

    glViewport (0, 0, (GLsizei) w, (GLsizei) h);
    glMatrixMode (GL_PROJECTION);
    glLoadIdentity ();
    gluPerspective(45.0, (GLfloat) w/(GLfloat) h, 1.0, 2000.0);
    glMatrixMode(GL_MODELVIEW);
    glLoadIdentity();


    glClearColor (0.0, 0.0, 0.0,1.0);
    glClear (GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);

}



typedef struct _CAMERA
{
    int x;
    int y;
    int z;
    int elevation;
    int heading;
}CAMERA;

CAMERA cam={0,0,100,0,0};

#define STEP 5.0
void showball(int x,int y,int z,int size,int flag)
{
    glPushMatrix();
    glTranslatef(x,y,z);
    glutWireSphere(size,8,8);
    glPopMatrix();
}
void showbox3d(int x,int y,int z,int size,int flag)
{
#define BOXSIZE 5.0


    glPushMatrix();
    glTranslatef(x,y,z);
    if (flag==1)
    {
        glutSolidCube(size);
    }else
    {
        glutWireCube(size);
    }


    glPopMatrix();
}

int r=0;

void show_sun()
{
    glColor3f(1,1,1);
    showball(0,0,0,5,0);
}

void show_moon()
{
    
    glColor3f(1,0,0);
    glPushMatrix();
    //公转
    glRotatef(((r/27)%360),0.0,0.0,1.0);
    //月地距离
    glTranslatef(5,0,0);
    showball(0,0,0,1,0);
    glPopMatrix();
}

void show_earth()
{
    glColor3f(0,1,0);
    glPushMatrix();

    //公转
    glRotatef(((r/365)%360),0.0,0.0,1.0);
    //日地距离
    glTranslatef(0,30,0);
    //自转
    glRotatef(((r)%360),0.0,0.0,1.0);
    
    showball(0,0,0,3,0);

    show_moon();
    glPopMatrix();
}

void display ( void )
{
    r+=10;
    if (r>3600000)
    {
            r=0;
    }

    glClear (GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);

    glLoadIdentity();  //加载单位矩阵
    gluLookAt (0, 0, cam.z, 0, 0, 0.0, 0.0, 1.0, 0.0);

    glTranslatef(cam.x,cam.y,0);

    glRotatef(cam.elevation,1.0,0,0);
    glRotatef(cam.heading,0.0,0.0,1.0);

    show_sun();
    show_earth();
    
    glutSwapBuffers();

}

void keyboard ( unsigned char key, int x, int y)
{
    switch (key) {
        case 27:
            exit(0);
            break;

        case 'w':
            cam.y+=10;
            break;
        case 's':
            cam.y-=10;
            break;
        case 'a':
            cam.x-=10;
            break;
        case 'd':
            cam.x+=10;
            break;
        case 'q':
            cam.heading+=10;
            break;
        case 'e':
            cam.heading-=10;
            break;
        case 'r':
            cam.elevation+=10;
            break;
        case 'f':
            cam.elevation-=10;
            break;
    }

}



int main(int argc, char** argv) {

    /* GLUT环境初始化*/
    glutInit (&argc, argv);
    /* 显示模式初始化 */
    glutInitDisplayMode (GLUT_DOUBLE | GLUT_RGBA | GLUT_DEPTH);
    /* 定义窗口大小 */
    glutInitWindowSize (800, 450);
    /* 定义窗口位置 */
    glutInitWindowPosition (100, 100);
    /* 显示窗口，窗口标题为执行函数名 */
    glutCreateWindow ( argv [ 0 ] );
    /* 调用OpenGL初始化函数 */

   // glutDisplayFunc ( display );
    glutIdleFunc(display);
    glutReshapeFunc ( reshape );
    glutKeyboardFunc ( keyboard );
    glutMainLoop( );


    return 0;
}
```