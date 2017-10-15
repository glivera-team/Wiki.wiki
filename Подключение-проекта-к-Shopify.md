## Подключение проекта к Shopify
1. В `config.yml` указываем URL магазина в секции `development`, например `my-store.myshopify.com`

2. В терминале запускаем: `slate deploy -m`. Slate скомпилит тему и создаст zip архив в папке `upload/`, а также откроет админку магазина в браузере.

3. Загрузить архив темы через админку Shopify - https://shopify.com/admin/themes

4. В `config.yml` указать **theme_id**:

   ![](https://monosnap.com/file/qT53U6inPXDmOpD4hsoiAR8VAKKdUr.png)

   **theme_id** - уникальный id для каждой темы, узнать его можно из админки shopify:

   ![](https://shopify.github.io/slate/assets/images/theme-id.png)

   или указать ‘live’ для активной темы (published).

5. Создать private app через админку Shopify (Generate credentials in the Shopify admin). Установить 

6. В `config.yml` указать password. Пароль берем тут: https://shopify.com/admin/apps/private

   ![](https://shopify.github.io/slate/assets/images/app-credentials.jpg) 

7. После этих манипуляций можно использовать команды Slate: `build`, `sync`, `watch`