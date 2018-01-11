### Links to installations
* [Java 9 JDK Download](http://www.oracle.com/technetwork/java/javase/downloads/jdk9-downloads-3848520.html)
* [Visual Studio Code](https://code.visualstudio.com/download)
* [Debian / Ubuntu / Linux Mint / derivatives JDK 9 installation](https://launchpad.net/~webupd8team/+archive/ubuntu/java)
* [Graphviz](https://graphviz.gitlab.io/download/)

### I will frequently use 
* `export PATH=/usr/lib/jvm/java-9-oracle/bin:/usr/lib/jvm/java-9-oracle/db/bin:/usr/lib/jvm/java-9-oracle/jre/bin:$PATH`
* `find com -type f -name "*.class" -print -delete -o -name "*.jar" -print -delete`
* `find com -type f -name "*.java" -print -exec javac {} +`
* `find com -type f -name "*.class" -print | cut -d. -f 1 | tr '/' '.'`

### For the session, I am using:
* [Linux Mint 18.3 Cinnamon](https://linuxmint.com/rel_sylvia_cinnamon_whatsnew.php)
* [Visual Studio Code](https://code.visualstudio.com/download)
    * [Java Extension Pack](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack)
    * [Build Java Web Apps](https://code.visualstudio.com/docs/java/java-tutorial)
* [Webupd8 PPA as mentioned above](http://www.webupd8.org/2015/02/install-oracle-java-9-in-ubuntu-linux.html)
* [Conky -- for statistics and system status](https://github.com/brndnmtthws/conky)
    * [My Conky Configuration is based on Green Apple Desktop](https://github.com/cptsky/conky/tree/master/Green%20Apple%20Desktop)

***
> I am currently using Java 8 and have NOT used java 9 in a real project.
> _Hence please forgive me for any mistakes and shortcomings in the explanations._
> _They are a reflection on my understanding and the links I tried to provide are excellent resources that go far and beyond this session._

> **I hope you enjoy it and are not too bored with the content!**