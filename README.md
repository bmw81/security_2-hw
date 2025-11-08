# Домашнее задание к занятию "`Защита хоста`" - `Белов Михаил`

### Задание 1

1. Установите eCryptfs.
```
sudo apt install ecryptfs-utils
```
2. Добавьте пользователя cryptouser.
```
sudo adduser cryptouser
```
3. Зашифруйте домашний каталог пользователя с помощью eCryptfs.
```
sudo mount -t ecryptfs /home/cryptouser /home/cryptouser
```

Пришлите снимки экрана домашнего каталога пользователя с исходными и зашифрованными данными.

`Исходные данные:`
![nocrypt data](/img/nocrypt_data.png)
`Шифрованные данные:`
![encrypted data](/img/encrypted_data.png)
`Попытка прочитать файл:`
![cat encrypted file](/img/cat_encrypted_file.png)


---

### Задание 2

1. Установите поддержку LUKS.
```
sudo apt-get install cryptsetup
```
2. Создайте небольшой раздел, например, 100 Мб.
![new part](/img/new_part.png)
3. Зашифруйте созданный раздел с помощью LUKS.
![LUKS-1](/img/LUKS-1.png)
![LUKS-2](/img/LUKS-2.png)
---

### Задание 3*

1. Установите apparmor.
![apparmor installed](/img/apparmor_installed.png)
2. Повторите эксперимент, указанный в лекции.
![ping as vi](/img/ping_as_vi.png)
3. Отключите (удалите) apparmor.
![apparmor remove](/img/apparmor_remove.png)
