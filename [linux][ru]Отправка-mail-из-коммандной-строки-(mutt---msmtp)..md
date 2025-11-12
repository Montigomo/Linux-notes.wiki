[Mutt](https://en.wikipedia.org/wiki/Mutt_(email_client)) текстовый почтовый клиент. Позволяет принимать (POP3, IMAP и т.д.) просматривать почтовые сообщения. По умолчании сомастоятельно не может отправлять почту, полагаясь в этом на [sendmail](https://en.wikipedia.org/wiki/Sendmail). В отдельной заметке скомпилируем mutt с ключом _--enable-smtp_ и попробуем его отправлять почту самостоятельно.  
[msmtp](https://en.wikipedia.org/wiki/Msmtp) - smtp клиент. Его будем использовать для отправки почты.  

Устанавливаем необходимый софт:  
````bash
apt install mutt msmtp
````  

Создаем необходимые папки и файлы конфигурации  
```bash
mkdir ~/.mutt &&  touch ~/.mutt/muttrc ~/.mutt/set touch /etc/msmtprc
````