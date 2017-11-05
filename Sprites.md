# Создание спрайта
```c++
int cRender.CreateSprite( LPCVOID data, size_t szData, UINT width = 0, UINT height = 0 );
```
### Параметры
<dl>
  <dt>data</dt><dd>Буфер изображения.</dd>
  <dt>szData</dt><dd>Размер буфера: <em>sizeof(data)</em>.</dd>
  <dt>width</dt><dd>Ширина изображения (по-умолчанию: 0).</dd>
  <dt>height</dt><dd>Высота изображения (по-умолчанию: 0).</dd>
</dl>

> Если не заданы ширина и высота, то размеры спрайта будет рассчитываться автоматически.

### Возвращаемое значение
Индекс спрайта в векторе класса.

# Рисование спрайта
```c++
void cRender.DrawSprite( float x, float y, UINT texture_num, D3DCOLOR Color = 0xFFFFFFFF );
```
### Параметры
<dl>
  <dt>x</dt><dd>Смещение по оси X.</dd>
  <dt>y</dt><dd>Смещение по оси Y.</dd>
  <dt>texture_num</dt><dd>Индекс спрайта.</dd>
  <dt>Color</dt><dd>Цвет спрайта (по-умолчанию: белый).</dd>
</dl>

# Пример
```c++
cRender render;

char logo[] = {
    0x42, 0x4D, 0x38, 0x10, 0x0E, 0x00, 0x00, 0x00, 0x00, 0x00,
    0x36, 0x00, 0x00, 0x00, 0x28, 0x00, 0x00, 0x00, 0x80, 0x02,
    0x00, 0x00, 0xE0, 0x01, 0x00, 0x00, 0x01, 0x00, 0x18, 0x00,
    0x00, 0x00, 0x00, 0x00, 0x02, 0x10, 0x0E, 0x00, 0x12, 0x0B,
    0x00, 0x00, 0x12, 0x0B, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
    0x00, 0x00, 0x00, 0x00, 0x44, 0x3C, 0x49, 0x45, 0x3D, 0x46
};

int iLogo;

HRESULT APIENTRY hEndScene( LPDIRECT3DDEVICE9 pDevice )
{
    render.CheckObjects( pDevice );

    // Рисуем спрайт в координатах [200,300]
    render.DrawSprite( 200, 300, iLogo );

    return pEndScene( pDevice );
}

void initRender()
{
    // Ширина и высота будет рассчитываться автоматически
    iLogo = render.CreateSprite( &logo, sizeof( logo ) );
}

void main()
{
    render.InitFunction = initRender;
}
```