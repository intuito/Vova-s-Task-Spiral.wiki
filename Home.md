Welcome to the Vova-s-Task-Spiral wiki!

# Vova-s-Task-Spiral

>Хотя, можешь попробовать  
>Интересно, что выйдет у тебя  
>Так задача забавная, можно даже наверн опубликовать  
>решение по управлению  

**<p align="right">Вова</p>**
## Динамическая система  

Пусть имеется управляемая система:

![](http://latex.numberempire.com/render?%5Cleft%5C%7B%5Cbegin%7Bmatrix%7D%0A%5Cdot%7B%5Crho%7D%28t%29%3DV%5Ccos%28%5Calpha%2Bu_1%28t%29%29sin%28%5Cbeta%2Bu_2%28t%29%29%2C%20%5Crho%280%29%3DR_0%2C%0A%5C%5C%20%0A%5Cdot%7B%5Cphi%7D%28t%29%3D%5Cdfrac%7BV%7D%7B%5Crho%28t%29%7Dcos%28%5Calpha%2Bu_1%28t%29%29cos%28%5Cbeta%2Bu_2%28t%29%29%2C%20%5Cphi%280%29%3D%5Cphi_0%2C%0A%5C%5C%0A%5Cdot%7Bz%7D%28t%29%3D-Vsin%28%5Calpha%2Bu_1%28t%29%29%2C%20z%280%29%3Dz_0.%0A%5Cend%7Bmatrix%7D%5Cright.&sig=72731c962180807bdec9220e9ab9b0e6)

**управление ограничено:** ![](http://latex.numberempire.com/render?%5Cleft%7Cu_1%28t%29%5Cright%7C%20%5Cleq%20u%5E%2A%2C%0A%5C%5C%0A%5Cleft%7Cu_2%28t%29%5Cright%7C%20%5Cleq%20u%5E%2A&sig=08d5f403c328fcaf69ad9ed51851ae69)  

углы α и β – **постоянны**, скорость V – **постоянна**.

## Программная и желаемые траектории  

Программная траектория задается как:  

![](http://latex.numberempire.com/render?%5Cleft%5C%7B%5Cbegin%7Bmatrix%7D%0A%0A%5Cdot%7B%5Crho_1%7D%28t%29%3DV%5Ccos%5Calpha%20%5Csin%5Cbeta%2C%20%5Crho_1%280%29%3DR_0%2C%0A%5C%5C%20%0A%5Cdot%7B%5Cphi_1%7D%28t%29%3D%5Cdfrac%7BV%7D%7B%5Crho%28t%29%2B%5Cnu%28t%29%7D%5Ccos%5Calpha%20%5Ccos%5Cbeta%2C%20%5Cphi_1%280%29%3D%5Cphi_0%2C%0A%5C%5C%0A%5Cdot%7Bz_1%7D%28t%29%3D-V%5Csin%5Calpha%2C%20z_1%280%29%3Dz_0.%0A%5C%5C%0A%5Crho_d%28t%29%3D%5Crho_1%28t%29%2B%5Cnu%28t%29%0A%5C%5C%0A%5Cphi_d%28t%29%3D%5Cphi_1%28t%29%0A%5C%5C%0Az_d%28t%29%3Dz_1%28t%29%2B%5Ceta%28t%29%0A%5Cend%7Bmatrix%7D&sig=6bfb0ac2c50933ce7383b162f9d2b865)

-где параметры ![](http://latex.numberempire.com/render?%5Crho_d%28t%29%2C%20%5Cphi_d%28t%29%2C%20z_d%28t%29&sig=1ab00f32f0fefe924efdd78f72f4c704) задают желаемую траекторию.
Переход от цилиндрических координат ![](http://latex.numberempire.com/render?%5Crho%28t%29%2C%20%5Cphi%28t%29%2C%20z%28t%29&sig=f199909fb5d9ff82592479c95af11ad8) к декартовым ![](http://latex.numberempire.com/render?x%28t%29%2C%20y%28t%29%2C%20z%28t%29&sig=2be0d1330656600d7dc96f634afb6ca0) осуществляется как:  

![](http://latex.numberempire.com/render?%5Cleft%5C%7B%5Cbegin%7Bmatrix%7D%0Ax%28t%29%3D%5Crho%28t%29%5Ccos%5Cphi%28t%29%0A%5C%5C%0Ay%28t%29%3D%5Crho%28t%29%5Csin%5Cphi%28t%29%0A%5C%5C%20%0Az%28t%29%3Dz%28t%29%0A%5Cend%7Bmatrix%7D%5Cright.&sig=161756145676c1cde2ea22196031b1e0)
## Задача  

Найти такой закон управления ![](http://latex.numberempire.com/render?%5Cinline%20u_1%28t%29%2Cu_2%28t%29&sig=0ded4c7cf237481a0bb26b1c83f9d1ae) для системы с параметрами:  

![](http://latex.numberempire.com/render?%5Cinline%20%5Cbegin%7Bmatrix%7D%0A%20R_0%3D1%2C%26%20%5Cphi_0%3D0%2C%20%26%20z_0%3D10%2C%5C%5C%20%0A%20%5Calpha%20%3D%2010%5Eo%2C%20%26%20%5Cbeta%3D%20-1%5Eo%2C%20%20%26%20V%3D1%2C%20%5C%5C%20%0A%20u%5E%2A%3D5%5Eo%2C%26%20%20%26%20%0A%5Cend%7Bmatrix%7D&sig=dee9342b56261a20c36494b9d536f643)  

![](http://latex.numberempire.com/render?%5Cinline%20%5Cbegin%7Bmatrix%7D%0A%5Cnu%28t%29%3D0.05%5Csin%2820%5Cpi%20t%29%2C%0A%5C%5C%0A%5Ceta%28t%29%3D-0.05%5Ccos%2820%5Cpi%20t%29.%0A%5Cend%7Bmatrix%7D&sig=eca2edc19c54b0a4bab5a2fb77c2817f)  

обеспечивающий близость между желаемой траекторией и траекторией управляемого объекта на уровне не менее 15 %.