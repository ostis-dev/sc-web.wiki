В файле server.conf описываются настройки серверной части приложения. Он должен быть создан по пути
 <b>server/server.conf</b>.

<table>
 <tr>
  <th>Параметр</th>
  <th>Описание</th>
  <th>Значение по умолчанию</th>
 </tr>

 <tr>
  <td><b>static_path</b></td>
  <td>Путь к статическим файлам клиента (данный параметр важен для разработки, на "боевых серверах" рекомендуем настраивать nginx для раздачи статических файлов)</td>
  <td>../client/static</td>
 </tr>

 <tr>
  <td><b>templates_path</b></td>
  <td>Путь к шаблонам на основе которых сервер строит html страницы</td>
  <td>../client/templates</td>
 </tr>

 <tr>
  <td><b>sctp_port</b></td>
  <td>Порт sctp-сервера</td>
  <td>55770</td>
 </tr>

 <tr>
  <td><b>sctp_host</b></td>
  <td>Адрес sctp-сервера</td>
  <td>localhost</td>
 </tr>

 <tr>
  <td><b>event_wait_timeout</b></td>
  <td>Время ожидания выполнения команды (секунды) sctp-сервером, если оно превышается, то команда считается не выполненной</td>
  <td>10</td>
 </tr>

 <tr>
  <td><b>idtf_serach_limit</b></td>
  <td>Максимальное количество реультатов при поиске подстроки в идентификаторах (то что выводится в варинатах при поиске по идентификтаору)</td>
  <td>30</td>
 </tr>

 <tr>
  <td><b>redis_host</b></td>
  <td>Адрес redis сервера (используется для поиска идентификаторов по подстроке)</td>
  <td>localhost</td>
 </tr>

 <tr>
  <td><b>redis_port</b></td>
  <td>Порт redis сервера</td>
  <td>6379</td>
 </tr>

 <tr>
  <td><b>redis_db_idtf</b></td>
  <td>Номер базы данных redis, которая используется для хранения идентификаторов (необходима для поиска по подстроке)</td>
  <td>0</td>
 </tr>

 <tr>
  <td><b>host</b></td>
  <td>Имя (адрес) сервера на котором размернута система</td>
  <td>localhost:8000</td>
 </tr>

 <tr>
  <td><b>google_client_id</b></td>
  <td>google id приложения для авторизации с помощью google</td>
  <td></td>
 </tr>

 <tr>
  <td><b>google_client_secret</b></td>
  <td>google secret приложения для авторизации с помощью google</td>
  <td></td>
 </tr>

 <tr>
  <td><b>super_emails</b></td>
  <td>Список email адресов системынх администраторов (gmail адреса). Данные пользователи после первого входа получат максимальные привелегии для работы с системой</td>
  <td></td>
 </tr>

 <tr>
  <td><b>db_path</b></td>
  <td>Путь к файлу БД, где хранятся авторизированные хотябы раз пользователи и информация по ним</td>
  <td>data.db</td>
 </tr>

</table>

Пример:
<pre>
idtf_serach_limit = 50
host = "ims.ostis.net"
super_emails = ["test@gmail.com"]
</pre>