# Создание шейдера
```c++
int cRender.CreatePixelShaderAssemble( char *assemble );
```
### Параметры
<dl>
  <dt>assemble</dt><dd>Код шейдера на ассемблере.</dd>
</dl>

### Возвращаемое значение
Индекс шейдера в векторе класса.
<hr>

```c++
int cRender.CreatePixelShader( char *hlsl, char *function_name = "main" );
```
### Параметры
<dl>
  <dt>hlsl</dt><dd>Код шейдера на HLSL.</dd>
  <dt>function_name</dt><dd>Название главной функции к шейдере (по-умолчанию: main).</dd>
</dl>

### Возвращаемое значение
Индекс шейдера в векторе класса.

# Применение
```c++
void cRender.SetPixelShader( UINT num_ps );
```
### Параметры
<dl>
  <dt>num_ps </dt><dd>Индекс шейдера.</dd>
</dl>

# Пример
Применяется шейдер к [[текстурам|Texture]] при рисовании на [[вершинный буфер|VertexBuffer]].
```c++
cRender render;

int shader;

char HLSL[] = R"(
float4 mainFunc(float2 uv : TEXCOORD) : COLOR
{
    float4 color = float4(0, 1, 0, 1);

    return color;
}
)";

HRESULT APIENTRY hEndScene( LPDIRECT3DDEVICE9 pDevice )
{
    render.CheckObjects( pDevice );

    // Заполняем вершинный буфер
    if ( render.DrawVertexBegin( 0, 0, 1920, 1080 ) )
    {
        // Сохранаяем все настройки рендера
        UINT state = render.SaveState( ST_FVF | ST_TEXTURE | ST_CONSTANT | ST_SHADER );

        // Применяем шейдер
        render.SetPixelShader( shader );

        // Рисуем вершинный буфер
        render.DrawVertexEnd();

        // Возвращаем настройки обратно
        render.RestartState( state );
    }
    return pEndScene( pDevice );
}

void initRender()
{
    shader = render.CreatePixelShader( hlsl_code, "mainFunc" );
}

void main()
{
    render.InitFunction = initRender;
}
```