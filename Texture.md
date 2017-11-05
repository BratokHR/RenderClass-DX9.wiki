# Описание
Текстура в классе служит как полотно для рисования.
# Создание текстуры
```c++
int cRender.CreateTexture( UINT width, UINT height );
```
### Параметры
<dl>
  <dt>width</dt><dd>Ширина текстуры.</dd>
  <dt>height</dt><dd>Высота текстуры.</dd>
</dl>

### Возвращаемое значение
Индекс текстуры в векторе класса.
# Рисование в текстуру
```c++
bool сRender.RenderTextureBegin( UINT num_texture );
...
void cRender.RenderTextureEnd();
```

### Параметры
<dl>
  <dt>num_texture</dt><dd>Индекс текстуры.</dd>
</dl>

### Возвращаемое значение
В случае успешного перевода рендера в текстуру, возвращается true, иначе false.
# Рисование текстуры
Вывод текстуры на экран происходит с помощью накладыванию текстуры на вершинный буфер.
```c++
void cRender.SetTexture( UINT stage, UINT num_texture );
```
### Параметры
<dl>
  <dt>stage</dt><dd>Номер регистра (s#). Как правило, для шейдера</dd>
  <dt>num_texture</dt><dd>Индекс текстуры.</dd>
</dl>

# Очистка текстуры
После каждого кадра отрисовки, нужно чистить текстуру.
```c++
void cRender.ClearTextures();
```

# Пример
```c++
cRender render;

int renderTexture;

HRESULT APIENTRY hEndScene( LPDIRECT3DDEVICE9 pDevice )
{
    render.CheckObjects( pDevice );

    // Переводим рендер в текстуру
    if ( render.RenderTextureBegin( renderTexture ) )
    {
    	// рисуем в ней

        // Сбрасываем рендер
        render.RenderTextureEnd();
    }

    HRESULT hRet = pEndScene( pDevice );

    // Очистка текстуры
    render.ClearTextures();

    return hRet;
}

void initRender()
{
    // Создание текстуры размерами 1920x1080
    renderTexture = render.CreateTexture( 1920, 1080 );
}

void main()
{
    render.InitFunction = initRender;
}
```