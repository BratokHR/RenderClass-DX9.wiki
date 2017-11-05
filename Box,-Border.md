# Box
Рисование плоскости:
```c++ 
void cRender.DrawBox( float x, float y, float width, float height, DWORD color );
```
### Параметры
<dl>
  <dt>x</dt><dd>Смещение по оси X</dd>
  <dt>y</dt><dd>Смещение по оси Y</dd>
  <dt>width</dt><dd>Ширина</dd>
  <dt>height</dt><dd>Высота</dd>
  <dt>color</dt><dd>Цвет</dd>
</dl>

# BoxBorder
Рисование рамки:
```c++ 
void cRender.DrawBorder( float x, float y, float width, float height, float size, DWORD Color );
```
### Параметры
<dl>
  <dt>x</dt><dd>Смещение по оси X</dd>
  <dt>y</dt><dd>Смещение по оси Y</dd>
  <dt>width</dt><dd>Ширина</dd>
  <dt>height</dt><dd>Высота</dd>
  <dt>size</dt><dd>Ширина рамки</dd>
  <dt>color</dt><dd>Цвет</dd>
</dl>

# Пример
```C++
cRender render;

HRESULT APIENTRY hEndScene( LPDIRECT3DDEVICE9 pDevice )
{
    // Рисование красной плоскости с координатами [200,200] размерами [300,500]
    render.DrawBox( 200, 20, 300, 500, 0xFFFF0000 );

    // Рисование зеленой рамки шириной 5px с координатами [400,500] размерами [50,75]
    render.DrawBorder( 400, 500, 50, 75, 5, 0xFF00FF00 );

    return pEndScene( pDevice );
}
```