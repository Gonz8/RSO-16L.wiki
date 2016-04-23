### Przygotowanie do pracy i pierwsze pobranie zawartości repozytorium
Na samym początku wymagane jest posiadanie klienta Git zainstalowanego w swoim systemie. Wszelkie istotne informacje dotyczące korzystania z Git możemy uzyskać wpisując w terminalu:
        _$ git help_

Następnie musimy określić własną nazwę oraz adres e-mail w systemie Git:
	_$ git config --global user.name „Your Name”_
	_$ git config --global user.email „address@example.com”_
 
Aby zaimportować repozytorium ze wspomnianego serwera należy wykonać polecenie:
	_$ git clone https://github.com/Gonz8/RSO-16L_

Wszystkie pliki zostaną sklonowane do nowo utworzonego katalogu, z poziomu którego należy utworzyć lokalne repozytorium:
	_$ git init_
Utworzone w ten sposób repozytorium jest już powiązane ze zdalną wersją (origin). Możemy to sprawdzić przy użyciu polecenia:
	_$ git remote -v_
