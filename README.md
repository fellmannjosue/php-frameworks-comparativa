# Comparativa · 9 Frameworks PHP

Repositorio central que reúne la **comparación de los 9 frameworks PHP** y enlaza a los
9 portales "Hola Mundo" (uno por framework).

Página estática (HTML) servida con Nginx.

## Los 9 portales
Symfony · Laravel · Laminas · Yii2 · CakePHP · Phalcon · CodeIgniter · Slim · Lumen
(cada uno en su repo `php-<framework>` bajo github.com/fellmannjosue)

## Docker
```bash
docker build -t php-frameworks-comparativa . && docker run -p 8080:80 php-frameworks-comparativa
```
Coolify: Build Pack **Dockerfile**, puerto **80**.
