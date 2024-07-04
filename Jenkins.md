### Wprowadzenie

Dobrą praktyką jest uruchamianie testów w *ciągłej integracji*, czyli regularnego łączenia gałęzi kodu z główną, i sprawdzanie, czy wprowadzone zmiany nie spowodowały błędów w działaniu oprogramowania. Wykorzystujemy do tego m.in. narzędzie [➡️Jenkins](https://www.jenkins.io/), które - ogólnie mówiąc - pozwala na uruchamianie kodu w pipelinie. Dzięki temu można świadomie sterować etapami budowania i wykonywania kodu oraz mieć pewność, że program jest uruchamiany w generalnie izolowanym środowisku.

### Pipeline

Głównym punktem mechanizmu jest plik `Jenkinsfile`, zawierający definicję pipeline Jenkinsa. Jest to sekwencja kroków wykonywanych przez Jenkinsa podczas budowania i wykonywania kodu. Można również dodać np. kroki wykonywane na zakończenie pracy pipelinu. Najważniejsze części naszego pipelinu to:

- ```
  agent { docker { image 'mcr.microsoft.com/playwright:v1.45.1-jammy' } }
  ```
  Zadania Jenkinsa wykonujemy w dedykowanym [➡️przez dokumentację](https://playwright.dev/docs/ci#jenkins) kontenerze dockerowym. Ogólnie można uruchamiać za pomocą `agent any`, ale wtedy trzeba pamiętać, żeby w środowisku, w którym uruchamiany jest Jenkins, zainstalować takie narzędzia, jak `node`, przeglądarki Playwrighta czy jego zależności systemowe. Zainstalowanie tych narzędzi jest trudne, jeżeli Jenkins jest uruchomiony w kontenerze.

- ```
  environment {
    USER_NAME = credentials("USER_NAME")
    PASSWORD = credentials("PASSWORD")
    API_KEY = credentials("API_KEY")
    BASE_TEAM_ID = credentials("BASE_TEAM_ID")
  }
  ```
  Testy korzystają ze stałych środowiskowych, które nie są zawarte w repozytorium. Lokalnie są odczytywane np. z pliku `.env`, natomiast w środowisku Jenkinsa trzeba je dodać ręcznie. Później są one odczytywane w pipelinie i ustawiane jako typowe stałe `process.env.`.

- ```
  stage("Run all Playwright tests") {
      when {
        expression {
          params.TAG == "All tests"
        }
      }
      steps {
        sh "npx playwright test"
      }
    }
  ```
  Nasz pipeline zawiera dwa warunkowe stage - jeden (przedstawiony powyżej) uruchamia się, jeżeli do uruchomienia joba podamy parametr `TAG=All tests`, jest to też wartość domyślna, czyli jeżeli nie podamy wartości tego parametru, to wpisze się właśnie wartość `All tests`. Podanie taga, np. `TAG=@space` sprawi, że uruchomi się ten drugi warunkowy stage, uruchamiający odpowiednio otagowane testy.

- ```
  always {
      echo "Post build action triggered ALWAYS"
      publishHTML([
        allowMissing: false,
        alwaysLinkToLastBuild: true,
        keepAll: true,
        reportDir: "playwright-report",
        reportFiles: "index.html",
        reportName: "Test Results Report"
      ])
    }
  ```
  Po każdym zakończonym jobie tworzony i zapisywany jest raport, dostępny w Jenkinsie w menu po lewo pod nazwą *Test Results Report*.

### Przygotowanie i instalacja

Aby poprawnie uruchomić testy w pipelinie Jenkinsa, trzeba wykonać takie kroki, jak:

- zainstalować Jenkinsa (bezpośrednio w środowisku hosta, lub jako kontener Dockera)
  - jeżeli instalujemy Jenkinsa przez Dockera na Linuxie (Linux jest hostem), to przykładowa komenda do uruchomienia wygląda tak:
    ```
    docker run -p 8080:8080 -p 5000:5000 -v <katalog_jenkinsa_host>:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock -v $(whick docker):/usr/bin/docker --name jenkins jenkins/jenkins
    ```
    Ustawienie `-v <katalog_jenkinsa_host>:/var/jenkins_home` pozwoli na to, że katalog ze wszystkimi ustawieniami, pluginami, jobami itd. Jenkinsa będzie współdzielony, czyli będą z niego korzystały instancje Jenkinsa zarówno te na hoście, jak i te z Dockera. Ustawienia `-v /var/run/docker.sock:/var/run/docker.sock` oraz `-v $(whick docker):/usr/bin/docker` pozwolą na korzystanie z Dockera przez Jenkinsa, czyli na wykonywanie komend Dockera wewnątrz konteneru Dockera.
    Trzeba również dopisać użytkownika `jenkins` do grupy `docker` (jeżeli taki użytkownik nie istnieje, to trzeba go też utworzyć), następnie trzeba nadać uprawnienia grupie `docker` do katalogu `/var/run/docker.sock`, oraz sprawdzić montowanie katalogu Jenkinsa w komendzie do uruchamiania kontenera. 

- uruchomić Jenkinsa
  - jeżeli próbujemy Jenkinsa w Dockerze na Linuxie, to przykładowa komenda jest podana powyżej

- zalogować się do Jenkinsa
- zainstalować pluginy takie jak:
  - Docker plugin
  - Docker pipeline
  - GitHub Plugin
  - HTML Publisher
- utworzyć nowy job w Jenkinsie
  - ustawić ewentualne parametry, np. `TAG` o wartościach takich, jak tagi w teście, np. `@space`
  - przypisać repozytorium z GitHuba w ustawieniach joba
- dodać credentiale o nazwach takich, jak w pipelinie, i wartościach takich, jak w `.env`
- dodatkowo można utworzyć webhooka na GitHubie, aby pipeline uruchamiał się automatycznie, ale to wymaga zdalnego Jenkinsa

### Pozostałe informacje

Możliwe, że zapomniałem podać jakiejś informacji typu plugin do zainstalowania, czy komenda do wykonania. Ale ogólny przebieg czynności jest taki, jak podano powyżej.

Staram się imitować działanie Jenkinsa w formie zdalnej, żeby możliwe było korzystanie z webhooków GitHuba. Obecnie (04.07.2024, 15:34) dostęp do Jenkinsa jest możliwy poprzez adres:
https://fc21-37-109-148-121.ngrok-free.app/
Ale zmienia się to za każdym razem, jak resetuję kontener ngroka.

