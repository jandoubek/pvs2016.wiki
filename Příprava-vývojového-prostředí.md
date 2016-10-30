Co je potřeba nainstalovat:
* **Git**
* **Gradle** ([https://gradle.org/gradle-download/](https://gradle.org/gradle-download/))
* **IntelliJ Idea + Android plugin** nebo **Android Studio**
* **Android SDK** (použijte SDK Manager - lze spustit přes IDE, zkratka CTRL+Shift+A slouží k vyhledávání v podstatě čehokoliv v rámci IDE, stačí zadat SDK Manager a následně ho spustit, doporučuji nainstalovat SDK pro Android s API verze 17, což jsem prozatím vybral jako nejnižší podporovanou verzi, ale ještě to projde diskuzí na jaké verze chceme cílit)

### Postup (pro IntelliJ Ideu s Android pluginem)
1. Vytvoření klonu repozitáře z Githubu (umístění si zvolte sami).
2. V IDE si vytvořte nový projekt, _File -> New -> Project..._ následně zvolte poslední možnost _Empty project_ a jako cestu k němu zvolte nově vytvořený repozitář, tedy _pvs2016_.
3. Následně až se vám nový projekt otevře, naimportujte nový modul, _File -> New -> Module from Existing Sources..._ a vyberte složku _app_ z repozitáře _pvs2016_ (mělo by být zatrhnuto _Import model from external model_ a výbrán _Gradle_, po kliknutí na _Next_ zaškrtněte _Use auto-import_ a ujistěte se, že je odškrtnuto _Create separate module per source set_).
4. V projektu _pvs2016_ si vytvořte nový soubor _local.propterties_ s obsahem _sdk.dir=/my_current_way_to/sdk_