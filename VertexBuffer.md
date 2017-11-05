# Описание
На вершинный буфер можно наложить текстуру, применить шейдер. Он создается автоматически классом, вам всего лишь нужно указать координаты и размеры буфера. Так же, рекомендуется сохранять настройки рендера, делается это через:
```c++
// Сохраняем настройки рендера
UINT state = cRender.SaveState( ST_FVF | ST_TEXTURE | ST_CONSTANT | ST_SHADER );

// рисуем

// Возвращаем настройки обратно
cRender.RestartState( state );
```
# Применение вершинного буфера
```c++
bool cRender.DrawVertexBegin( float x, float y, float width, float height );
```
### Параметры
<dl>
  <dt>x</dt><dd>Смещение по оси X</dd>
  <dt>y</dt><dd>Смещение по оси Y</dd>
  <dt>width</dt><dd>Ширина вершинного буфера</dd>
  <dt>height </dt><dd>Высота вершинного буфера</dd>
</dl>

### Возвращаемое значение
В случае успешного заполнения вершинного буфера возвращается true, иначе false
# Пример
```c++
HRESULT APIENTRY hEndScene( LPDIRECT3DDEVICE9 pDevice )
{
    render.CheckObjects( pDevice );

    // Заполням вершинный буфер
    if ( render.DrawVertexBegin( 0, 0, 1920, 1080 ) )
    {
        // Сохранаяем все настройки рендера
        UINT state = render.SaveState( ST_FVF | ST_TEXTURE | ST_CONSTANT | ST_SHADER );

        // применяем шейдеры, текстуры...

        // Рисуем вершинный буфер
        render.DrawVertexEnd();

        // Возвращаем настройки обратно
        render.RestartState( state );
    }

    return pEndScene( pDevice );
}
```