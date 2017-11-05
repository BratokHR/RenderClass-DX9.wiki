# Создание линий
```c++ 
int cRender.CreateLine();
```
### Возвращаемое значение
Индекс линии в векторе класса.

# Рисование текста
```c++
void cRender.DrawLine( UINT num_line, float x1, float y1, float x2, float y2, DWORD color, float size = 1.0f );
```
### Параметры
<dl>
  <dt>num_line</dt><dd>Индекс линии</dd>
  <dt>x1</dt><dd>Смещение по оси X</dd>
  <dt>y1</dt><dd>Смещение по оси Y</dd>
  <dt>x1</dt><dd>Смещение по оси X</dd>
  <dt>y1</dt><dd>Смещение по оси Y</dd>
  <dt>color</dt><dd>Цвет линии</dd>
  <dt>size</dt><dd>Ширина линии (по-умолчанию: 1px)</dd>
</dl>

# Пример
``` c++
cRender render;

int line;

HRESULT APIENTRY hEndScene( LPDIRECT3DDEVICE9 pDevice )
{
    render.CheckObjects( pDevice );

    // Белая линия будет рисоваться от [100,100] до [500,500], шириной 30px
    render.DrawLine( line, 100, 100, 500, 500, 0xFFFFFFFF, 30.0f );

    return pEndScene( pDevice );
}

void initRender()
{
    line = render.CreateLine();
}

void main()
{
    render.InitFunction = initRender;
}
```