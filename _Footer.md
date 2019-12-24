Класс Server

bool Start()
запускает прослушивание подключения клиентов

bool Stop()
останавливает прослушку подключения клиентов

bool SendMessage(string message)
отправляет сообщение от сервера всем клиентам на сервере

List<string> ClientInfo()
выводит список подключенных пользователей, ip адрес и время первого подключения
Пример:
var res = server.ClientIbfo();
foreach(var item in res)
{ Form.WriteText(item+"\n");}

bool Ban(string name)
отключает от сервера клиента, удаляет из списка
