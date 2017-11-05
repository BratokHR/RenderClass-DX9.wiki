# Создание шрифта
```c++ 
int cRender.CreateFont( int size, UINT style, LPCSTR font_name );
```
### Параметры
<dl>
  <dt>size</dt><dd>Размер шрифта.</dd>
  <dt>style</dt><dd>Стиль шрифта.</dd>
  <dt>font_name</dt><dd>Имя шрифта.</dd>
</dl>

### Возвращаемое значение
Индекс шрифта в векторе класса.

# Рисование текста
```c++
void cRender.DrawText( LPSTR text, float x, float y, UINT align, DWORD Color, UINT font_num );
```
### Параметры
<dl>
  <dt>text</dt><dd>Текст</dd>
  <dt>x</dt><dd>Смещение по оси X</dd>
  <dt>y</dt><dd>Смещение по оси Y</dd>
  <dt>align</dt><dd>Выравнивание текста</dd>
  <dt>Color</dt><dd>Цвет текста</dd>
  <dt>font_num</dt><dd>Индекс шрифта</dd>
</dl>

# Пример
``` c++
cRender render;

// index: 0         1        2
int fontArial, fontTahoma, fontTNR;

HRESULT APIENTRY hEndScene( LPDIRECT3DDEVICE9 pDevice )
{
    render.CheckObjects( pDevice );

    for ( int i = 0; i < 3; i++)
        render.DrawText( "Render class, for()", 200, 100 + 20 * i, DT_LEFT, 0xFFFFFFFF, i );

    render.DrawText( "Render class, font:Tahoma", 300, 100, DT_LEFT, 0xFF00FF00, fontTahoma );

    return pEndScene( pDevice );
}

void initRender()
{
    fontArial = render.CreateFont( 14, FW_BOLD, "Arial" );
    fontTahoma = render.CreateFont( 18, FW_MEDIUM, "Tahoma" );
    fontTNR = render.CreateFont( 30, FW_LIGHT, "TNR" );
}

void main()
{
    render.InitFunction = initRender;
}
```