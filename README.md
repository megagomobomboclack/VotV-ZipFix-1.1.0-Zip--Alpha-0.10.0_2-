[README.txt](https://github.com/user-attachments/files/36843011/README.txt)
VotV ZipFix 1.1.0 — фикс потери данных на Zip-диске (Alpha 0.10.0_2)
=====================================================================

Содержимое:
  ZipFix-1.1.0.zip         — установка через Gale (Settings/Mods -> Install from file)
                             или любой Thunderstore-совместимый менеджер.
  ZipFix-1.1.0-manual.zip  — ручная установка (распаковать в папку shimloader\mod или
                             Binaries\Win64\Mods); внутри INSTALL.txt.
  ZipFix\                  — та же папка мода в распакованном виде (можно просто
                             скопировать в ...\shimloader\mod\).

Кратко: блоки, записанные с флоппи на Zip-диск через буфер ПК, больше не пропадают
после извлечения и повторной вставки Zip-диска.

Требования: Voices of the Void Alpha 0.10.0_2, UE4SS 3.x (Gale / unreal_shimloader).
Проверено на UE4SS v3.0.1 Beta #0. Игру не патчит: только Lua-хуки, сохранения и pak
не изменяются, обычные флоппи-диски не затрагиваются.

Проверка: после запуска игры в C:\Users\Public\votvfix\zipfix.log должны быть
4 строки "hook registered" и "ZipFix ready".
