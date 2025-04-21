### Безопасность

Система безопасности macOS может помешать вам открыть Cyberiada IDE. Для того, чтобы обойти ограничение, нужно найти клиент через Finder, кликнуть правой кнопкой мыши на файл и нажать «Открыть». После этого появится меню с предупреждением, в котором снова нужно нажать на кнопку «Открыть».

### avrdude

Для того, чтобы загрузчик мог прошивать устройства Arduino, ему понадобится [avrdude](https://github.com/avrdudes/avrdude). Его можно установить через [Homebrew](https://brew.sh/), либо через [MacPorts](https://www.macports.org/). Также avrdude можно самостоятельно [собрать из исходников](https://github.com/avrdudes/avrdude/wiki/Building-AVRDUDE-for-macOS). 

#### Установка avrdude через Homebrew

1. Открыть терминал на macOS: терминал лежит в папке `Applications/Utilities`, можно найти через Finder.
2. Установить [Homebrew](https://brew.sh/), введя следующую команду (также потребуется ввести пароль и нажать Enter): 
  ```bash
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
  ```
3. Установить [avrdude](https://formulae.brew.sh/formula/avrdude): `brew install avrdude`
4. Перезапустить Cyberiada IDE, если он был до этого запущен.


