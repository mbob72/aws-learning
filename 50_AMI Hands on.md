🟦 Контекст: про какой сервис речь

Это раздел курса про Amazon EC2 и AMI (Amazon Machine Image).
Записывается демонстрация, как:

Создать EC2-инстанс, запустить на нём Apache через user data.

Сохранить состояние машины в виде AMI.

Запустить новый EC2-инстанс из собственного AMI, что позволяет избежать повторной установки ПО и ускорить запуск.

🟩 Саммари (что важно понять в этой части)

AMI — это образ (шаблон) виртуальной машины EC2, который включает ОС + установленное ПО + конфигурацию.

Сначала запускают обычный EC2-инстанс и устанавливают Apache через user data.

После успешного запуска и установки Apache — состояние машины сохраняют в пользовательский AMI.

Затем из этого AMI запускают новый инстанс:

он запускается быстрее, потому что все зависимости уже установлены.

в user data добавляют только то, что меняется (например, создание HTML-файла).

В итоге демонстрируется главный смысл AMI:

быстрые и масштабируемые деплои,

без повторной установки тяжёлого ПО,

возможность хранить стандартные образы с уже подготовленным окружением.

🟦 Полный перевод текста

Теперь давайте попрактикуемся с AMI.

Для этого я запущу новый инстанс EC2 и перейду в обновлённый интерфейс. Прокручу вниз, выберу Amazon Linux 2, снова прокручу, выберу тип t2.micro.

Выберу ключевую пару easy to draw — но это сейчас не важно.

Прокручиваю дальше, открываю настройки сети и выбираю существующую security group — мой старый launch-wizard-1.

Хранилище оставляю прежним. В блоке Advanced details прокручиваю вниз до User data.

Сюда я вставлю всё, кроме последней строки.
В первых четырёх строках у нас установка HTTPD (Apache Web Server).
В последней строке — создание index.html, но сейчас мы не хотим создавать файл, потому что наша задача — сделать AMI только с установленным HTTPD.

Поэтому копируем всё, кроме последней строки (systemctl).

Запускаем инстанс.

Инстанс стартует, и при запуске EC2 выполнит user data-скрипт и установит Apache.

Если я попробую открыть публичный IPv4 сейчас — ничего не выйдет: соединение отвергнуто.
Даже если указать протокол HTTP, всё равно рано: инстанс нуждается во времени, чтобы выполнить user data.

Даже если в консоли статус «Running», скрипт всё еще выполняется. Занимает обычно 1–2 минуты.

Нужно просто подождать.
После обновления страницы через пару минут появится тестовая страница Apache.

(Видео ставится на паузу.)

Итак, прошло примерно две минуты, и теперь я вижу тестовую страницу Apache. Всё работает.

Теперь мы хотим создать AMI, чтобы сохранить текущее состояние нашего инстанса и использовать его повторно.

Правым кликом → Image and templates → Create image.
Назовём его demo image.

Параметры оставляем по умолчанию → Create image.

Теперь AMI создаётся.
Слева переходим в AMIs — здесь виден наш demo AMI в статусе pending. Нужно немного подождать, пока статус станет available.

После создания AMI мы можем запустить из него новые инстансы:
или через кнопку Launch instance from AMI,
или через обычный мастер создания инстанса — вкладка My AMIs.

Выбираю наш demo image.

Снова прокручиваем вниз, выбираем ключевую пару (или нет — по желанию),
в сетевых настройках указываем существующую security group.

В блоке Advanced details внизу я добавляю user data:

копирую первые три строки (с решёткой),

и последнюю строку, где echo создаёт новый index.html.

То есть мы только создаём файл, а вот HTTPD больше не устанавливаем — он уже внутри AMI.
Благодаря этому загрузка новая машины будет значительно быстрее.

Запускаем инстанс.

Выбираю его в списке — жду, пока полностью запустится.

Теперь беру его публичный IP — и вижу «Hello World».

Запуск действительно быстрее, потому что HTTPD уже был установлен заранее.

В этом и состоит сила AMI:
можно заранее установить безопасность, агенты мониторинга, большое ПО, зависимости…
всё, что обычно занимает 2–3 минуты или дольше.
Потом сохранить в AMI и просто запускать готовые инстансы.

На выходе — быстрый запуск, масштабируемость и экономия времени.

Демо закончено.

Чтобы всё почистить, нужно выделить два созданных инстанса и terminate.

--------------

So let's go ahead and practice using AMX. For this, I'm going to launch an instance, and I'm going to go into this new experience. So I will scroll down. We'll choose Amazon Linux 2. I will scroll down again. We'll use the G2 micro. I will select the easy to draw as my key pair but it doesn't really matter. Then I will scroll down. I would edit the network settings and I will select an existing security group being my launch wizard one from before. Then we'll have the same storage and for advanced details, I will scroll down and I will go for user data, but this time you're going to copy everything, but the last line. So, in the first four lines, we actually install HTTPD which is the Apache web server. In the last line, we create an index file but right now we don't want to create an index file want to do everything but that to create an AMI out of it. So we just copy everything. Remember, the last line is the system CTL command. And then we launch our instance. So our instance is launched and what's going to happen is that the instance is going to launch that's right here. And then it's going to run through the EC two, using the script and it's going to install the Apache web server. So if I'm too quick and I try to open right now, this public IPV four and try to enter into it, as you can see, it doesn't work. I'll get a connection, error, refused and so on. I need to make sure I'm also using the HTTP protocol, of course, but it, it just won't work, right? Because you need to give it a bit of time. Even if it says 'running', you need to give it time for the EC two user data script to run for the first time. So this might take a minute. This might take two minutes. Okay. But don't be in a rush, just wait for it to be done. And then at some point when you refresh you will see the screen. So let me pause the video. And it took about two minutes, but now I have my test page and this is the basic page from the Apache web server. And therefore we are good to go. So what we're going to do out of it is we're going to create an AMI because we want to just save the state of our EC two instance and reuse that. So I right click and I will do image and templates and then I will create an image. So we'll call this one 'demo image' and we're going to create our own AMI. And then we have these settings right here. We'll just leave it as is. Go here and click on create image. So now what's going to happen is that an AMI is going to be created. So if I go to the left-hand side and click on AMI's, as we can see here, my demo AMI is registered. And right now the status is pending because it is being created. So what I need to do is to be a little bit patient and for it to go into the created state. So my Amazon AMI is now created. And what I can do now is I can launch instances from this AMI by clicking here. Or if you are in the instance creation page, we can launch instances. And this one is called 'From AMI'. And in here in the quick start we get access to the ones we know but you can also go into the 'my AMI's tab'. Okay. And you have the ones owned by me and you can choose the demo image that you just created from before. So in that case, you scroll down, you select to key pair or not, just up to you. Network settings, again, we edit them and we just select the existing launchers in one security group. And what I'm going to do is that in the advanced, at the very bottom, I'm going to enter some user data. So I copy the first three lines, okay. Which are starting with the hash. And then the last line, which is the echo on the new line. And so what we do is that we only just write a new file. So we don't need to reinstall HTTPD because this AMI already contains HTTPD which is why we will speed up in the boot up time. This is why you would create an AMI. So we launch an instance and now the instance is launched. So I can just click on it. This is the one from the AMI. I need to wait for it to be fully created. My instance from my AMI is now running. I take the public IP address and then I see the 'Hello World' from this. And as you can see, this was much quicker because we didn't have to install HTTPD again. So this is the whole power of AMI's. And you can imagine, well, it could be just more than that. It could be security software, a lot of prerequisite software, and so on, you install it, it maybe it takes two, three minutes to do it. Then you package it as an AMI, and then you just start from the AMI, maybe do some end customization at the end but you have a much faster boot-up. And you're good to go. So that's it for this demo. Now to get back from this what you do is that you take your two instances and you can terminate them. And that's it.