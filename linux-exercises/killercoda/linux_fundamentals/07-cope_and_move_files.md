<h1>Урок 7: Копирование и перемещение файлов</h1>

<br>
<h2>1. Копирование файлов</h2>
<pre>
Для начала давайте посмотрим, как скопировать файл. 
Копирование означает, что мы копируем существующий файл в новое имя файла или в новое место. 
Исходный файл остается доступным.

В этой лабораторной работе мы подготовили структуру каталогов с файлами. 
Давайте посмотрим.

<img width="210" height="503" alt="image" src="https://github.com/user-attachments/assets/7782eeac-1484-4ff8-aeb5-e5742587955c" />

Здесь мы использовали новую команду tree. 
Она рекурсивно показывает содержимое каталога. 
Рекурсивно означает, что если есть подкаталог, то будет показано и его содержимое.

Команда для копирования файла — cp. Использовать ее очень просто:

cp source target

Хорошо, мы знаем команду, давайте ее применим. 
Но сначала нам нужно создать каталог, в который мы будем копировать файлы.

<img width="215" height="37" alt="image" src="https://github.com/user-attachments/assets/2c124f46-adb8-47f2-9238-694545786505" />

Перейдем в исходный каталог

<img width="201" height="39" alt="image" src="https://github.com/user-attachments/assets/974c276f-42ac-4c88-ab4a-ced3a4fcfd76" />

Теперь мы можем скопировать один файл в целевой каталог. 
С нашего текущего местоположения цель находится на один уровень выше, 
поэтому нам нужно использовать .. для того, чтобы сказать go to parent directory.

<img width="317" height="40" alt="image" src="https://github.com/user-attachments/assets/4079dbcf-10c7-44af-823b-03540d816647" />

Хорошо, файл у нас есть?

<img width="389" height="55" alt="image" src="https://github.com/user-attachments/assets/c4ce1c59-eb89-4ec5-b3cf-0f627b80fda3" />

Исходный файл по-прежнему находится в текущем каталоге?

<img width="297" height="56" alt="image" src="https://github.com/user-attachments/assets/523b0f9b-9262-4004-9e57-ba24d71cdf1e" />

Да! Это работает.

Скопируйте и измените имя файла
Очевидно, что мы можем использовать cp не только для копирования файлов, но и для изменения имени целевого файла.

В предыдущем примере мы скопировали one файл. 
Давайте скопируем этот файл еще раз, но так, чтобы в целевом каталоге было два файла.

<img width="405" height="43" alt="image" src="https://github.com/user-attachments/assets/246b4f38-5da2-4953-9e6a-6276e23fe6d9" />

Давайте проверим

<img width="351" height="93" alt="image" src="https://github.com/user-attachments/assets/91d996ac-7af3-4962-a506-2204f4deee33" />

Итак, мы знаем, как копировать файлы. 
Но знаем ли мы, например, как скопировать два файла?

copy sourcefile1 targetfile1 а потом copy sourcefile2 targetfile2? 
Ну да, можно и так. И для трех файлов тоже. Для 10 файлов? Да, почему бы и нет. Для... ? :)

Хорошо, не торопитесь, мы еще вернемся к этому. А сейчас давайте посмотрим, как можно скопировать два или более файлов за один раз.

Вот что мы сделаем:

cp file1tocopy file2copy file3tocopy targetlocation

Итак, последний параметр указывает, куда копировать все файлы, перечисленные в параметрах (но, конечно, в последнюю очередь).

<img width="376" height="39" alt="image" src="https://github.com/user-attachments/assets/b2a56d18-03fc-493c-8f20-f82ad14bb130" />

Хорошо, есть ли у нас эти файлы в targetdir?

<img width="309" height="107" alt="image" src="https://github.com/user-attachments/assets/0fdd432b-da90-4061-bdd0-d9b3e3f0beaa" />

Да, есть.

Мы можем легко скопировать множество файлов, используя подстановочные знаки.

В Linux есть несколько подстановочных знаков. Здесь мы используем только два.

? Этот подстановочный знак заменяет один символ. 
Итак, если мы хотим скопировать все файлы, имена которых начинаются с my и заканчиваются на file, 
но между ними есть что-то еще, например a, g или 6, 
но это должен быть только один символ (то есть что-то вроде my3file, но не myFGfile), я могу использовать ?. 
Это будет выглядеть так my?file.

* Этот подстановочный знак заменяет все символы любой длины.
* В последнем примере, если мы хотим скопировать my1file и myFGfile, мы будем использовать my*file.
Если вы хотите узнать больше о подстановочных знаках, запустите man 7 glob (и выйдите с помощью q).
Мы поговорим о man в другой лаборатории!

Хорошо, давайте попробуем.

<img width="327" height="207" alt="image" src="https://github.com/user-attachments/assets/dda62813-3ba7-44e4-925c-0c92fbe5d35f" />

<img width="330" height="54" alt="image" src="https://github.com/user-attachments/assets/378b3235-856d-41d5-88cd-143e3734d1d8" />

У нас 10 файлов, верно?

<img width="416" height="241" alt="image" src="https://github.com/user-attachments/assets/1e92ed16-6f2c-40d6-a6d9-1af77584db30" />

У нас 9 файлов. Почему? Пожалуйста, попробуйте найти ответ самостоятельно!

Мы уже скопировали файлы. Давайте попробуем скопировать всю структуру каталогов, а не только файл или файлы.

Сначала нам нужно перейти в родительский каталог.

<img width="196" height="39" alt="image" src="https://github.com/user-attachments/assets/ce963023-ecc8-4523-b69c-c818a0215f6d" />

а теперь мы можем скопировать всю структуру:

<img width="301" height="20" alt="image" src="https://github.com/user-attachments/assets/82e73b10-df34-4124-935a-b4a43a657fc6" />

-R аргумент означает рекурсивное копирование. Чтобы понять это, вернитесь к началу, где мы обсуждали tree

<img width="384" height="292" alt="image" src="https://github.com/user-attachments/assets/a81ac830-e3f5-449e-9c68-7925cea274de" />

Мы скопировали всю структуру.

Теперь важный момент. Пожалуйста, помните, что целевой каталог не должен существовать. 
Что произойдет, если каталог существует? Давайте посмотрим!

<img width="215" height="39" alt="image" src="https://github.com/user-attachments/assets/76447c46-532b-43ab-b7b6-eda2b1151f38" />

Теперь у нас есть testdir каталог, и мы готовы рекурсивно скопировать все файлы из sourcedir. 
Мы делаем это точно так же, как и раньше.

<img width="274" height="37" alt="image" src="https://github.com/user-attachments/assets/de9ceb42-fe13-4ef3-bc1c-ac0a70b86036" />

Рекурсивное копирование предполагает, что вы хотите скопировать всю структуру в testdir каталог.

<img width="355" height="74" alt="image" src="https://github.com/user-attachments/assets/b52b7de9-30b5-453b-8069-18c617906144" />

Здесь мы видим, что вся структура копируется в каталог.

<img width="376" height="289" alt="image" src="https://github.com/user-attachments/assets/4bcb6d44-4b80-4bf2-b5fb-cdfc1b3a9255" />

</pre>


<br>
<h2>2. Перемещение файлов</h2>
<br>
<pre>
Итак, мы знаем, как копировать файлы. 
Однако иногда нам нужно переместить файл из одного места в другое. 
Для этого нам нужно использовать команду mv. 
Она используется примерно так же, как cp, но... проще.

Давайте очистим экран.

<img width="161" height="24" alt="image" src="https://github.com/user-attachments/assets/b3f18599-afbd-44cd-8a5d-a2decb9197d2" />

Создадим еще одну папку:

<img width="229" height="39" alt="image" src="https://github.com/user-attachments/assets/4adaeb0d-a9ec-4841-8893-3bbb6c974f3d" />

И наконец, мы готовы переместить наш первый файл.

<img width="432" height="156" alt="image" src="https://github.com/user-attachments/assets/6e23e15f-f127-4b65-93dd-886ed6f8e245" />

Готово. Очевидно, что мы можем перемещать файлы и менять их названия:

<img width="435" height="173" alt="image" src="https://github.com/user-attachments/assets/8669de97-85d2-4dce-b635-df413c276309" />

Как и в случае с cp, мы можем переместить несколько файлов в другое место. Это выглядит так:

mv file1 file2 file3 targetlocation

Давайте попробуем:

<img width="432" height="139" alt="image" src="https://github.com/user-attachments/assets/d9a68176-3dfd-46eb-b08d-7cbb6f47ede6" />

И наконец, мы можем переместить все каталоги.

<img width="408" height="325" alt="image" src="https://github.com/user-attachments/assets/2b406e04-44fd-4063-b7a8-f9abb2c1b93f" />

Это работает так же, как cp при перемещении в существующий каталог:

<img width="390" height="449" alt="image" src="https://github.com/user-attachments/assets/76e98852-f560-4230-bdf1-0dafb29ef0b2" />

</pre>


<br>
<h2>3. Больше возможностей</h2>
<br>
<pre>
Чтобы скопировать файл или, точнее, его содержимое, мы можем использовать перенаправление.

У нас есть специальный файл — .profile. Давайте воспользуемся им, чтобы скопировать содержимое.

<img width="492" height="58" alt="image" src="https://github.com/user-attachments/assets/3aa5355d-3370-49b2-859e-a8f25ed064cc" />

Файл не существует.

<img width="442" height="77" alt="image" src="https://github.com/user-attachments/assets/ba70ae99-1a17-4ceb-91c9-de87d13895d8" />

Теперь у нас есть новый файл. Посмотрим, скопировалось ли содержимое.

Мы можем сделать это простым способом:

<img width="407" height="358" alt="image" src="https://github.com/user-attachments/assets/3eb3240e-4843-4d03-b7bf-303ab3deae37" />

таким образом мы визуально убедились, что файлы идентичны. 
Но что, если файл содержит 10 000 строк? Будем ли мы проверять каждую строку? Нет.

Мы можем проверить, есть ли различия между двумя файлами. 
Для этого мы используем новую команду — diff. Это способ сравнения двух файлов.

<img width="370" height="37" alt="image" src="https://github.com/user-attachments/assets/694705d4-cd24-46cc-8b55-0c913ad83413" />

Отсутствие вывода означает, что оба файла идентичны.

Существуют и другие способы копирования файлов. 
Даже для копирования и преобразования контента в процессе работы. 
Но это базовый урок, поэтому мы не будем на них останавливаться.

</pre>
