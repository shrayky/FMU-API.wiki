# Настройка логирования в couchdb

По умолчанию у коуча очень большие и быстрорастущие логи. Что бы их ограничить нужно сделать:

### 1. зайти в Fauxton (localhost:5984/_utils или localhost:6984/_utils для моей сборки)

### 2. перейти в настройки:
<img width="511" height="331" alt="image" src="https://github.com/user-attachments/assets/ab2cacce-bb6c-4c27-a5b5-8003a3901045" />

### 3. добавить новую настройку:
<img width="541" height="426" alt="image" src="https://github.com/user-attachments/assets/4567f70b-c49b-4557-9af2-dd0bf021fb7a" />

### 4. Написать section - log, name - level, value - none
<img width="387" height="443" alt="image" src="https://github.com/user-attachments/assets/a4566f54-ac6e-496b-bffb-01b012bae8f8" />

### 5. Настройка появится в таблице:
<img width="1515" height="258" alt="image" src="https://github.com/user-attachments/assets/93f49b8d-5ba4-4151-9082-041802cc71aa" />

После этого логи создавать не будут. Если они зачем то будут нужны, то просто поменяйте их до нужного уровня.
