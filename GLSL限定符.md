## 限定符
* const
* varying
* attribute
* uniform
* Samplers

### uniform
外部application传递给vertex/fragment shader 变量修饰
* 它通过glUniform**()
* 在vertex/fragment shader程序内部，uniform和const类似，表示它不能被shader修改

注意：
* 被uniform修饰的变量，只能被shader使用，不能被修改
* 如果uniform在vertex/fragment 两者的声明方式一样，则它们可以被vertex/fragment共享

使用场景：
* 变换矩阵/材质/光照/颜色等

使用：

uniform mat4 viewProjMatrix；// 投影与模型视图矩阵

uniform mat4 viewMatrix；// 模型视图矩阵

uniform mat4 lightPosition；// 光源位置


### attribute
只能在vertex shader中使用，不能在fragment shader 中声明和使用
* 在application中，glBindAttribLocation()函数，来绑定每个变量的位置
* 然后再使用glVertexAttribPointer()为变量赋值
* 可以使用glGetAttribLocation()来获取变量

使用场景：
* 顶点坐标/法线/纹理坐标/顶点颜色等

使用：

attribute vec4 a_position；

gl_position = viewProjMatrix * a_position；


### varying（传递）
* 表示从顶点着色器传递到片元着色器传递数据使用，一般会传递颜色值
* 必须保证vertex/fragment shader两者中的声明必须保持一致

vsh：顶点着色器

fsh：片元着色器

后缀名是给开发者看的

### Samplers
* 一种特殊的 uniform，用于呈现纹理。sampler 可用于顶点着色器和片元着色器



