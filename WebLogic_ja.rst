WebLogic 12cを利用する際の注意点
********************************************************************************

.. list-table:: 確認環境のバージョン情報
    :widths: 12 12 12 12 12 14 14 12
    :header-rows: 1

    * - terasoluan-gfw
      - OS
      - Java
      - WebLogic
      - RDBMS
      - Browser
      - Mail Server
      - Message Queue
    * - 5.4.1.RELEASE
      - CentOS 7.3
      - OracleJDK 8u151
      - WebLogic 12.2.1.2
      - Oracle 12.1.0.2.0
      - Firefox ESR 38 (38.8.0)
      - Postfix 2.10.1 + Dovecot 2.2.10
      - ActiveMQ 5.14.5

weblogic.xmlの追加
================================================================================

- Web アプリケーションの\ ``WEB-INF``\ ディレクトリ内のクラス（ライブラリ）を、WebLogicの\ ``lib``\ディレクトリ内のクラス（ライブラリ）より優先してロードするために以下の設定をする。WebLogicには、WebLogicの\ ``lib``\ディレクトリにクラス（ライブラリ）が格納されており、Webアプリケーションのクラス（ライブラリ）と競合して例外がスローされるためである。

`projectName-web/src/main/webapp/WEB-INF/weblogic.xml`

.. code-block:: xml

    <container-descriptor>
        <prefer-web-inf-classes>true</prefer-web-inf-classes>
    </container-descriptor>

WebLogicの\ ``<DOMAIN_HOME>/bin/setDomainEnv.sh``\ の\ ``JAVA_OPTIONS``\ にパラメータ\ ``-DANTLR_USE_DIRECT_CLASS_LOADING=true``\ の追加が必要である。

.. note::

   \ ``prefer-web-inf-classes``\を\ ``true``\にすると、Webアプリケーションの"antlr.jar"が優先され、Webアプリケーションのデプロイ時に\ ``java.lang.ClassCastException: antlr.CommonToken cannot be cast to antlr.Token``\ という例外がスローされる可能性がある。Webアプリケーションのデプロイには、WebLogicの"antlr.jar"が利用されなければならないためである。

`<DOMAIN_HOME>/bin/setDomainEnv.sh`

変更前

.. code-block:: sh

    JAVA_OPTIONS="${JAVA_OPTIONS}"
    export JAVA_OPTIONS

変更後

.. code-block:: sh

    JAVA_OPTIONS="${JAVA_OPTIONS} -DANTLR_USE_DIRECT_CLASS_LOADING=true"
    export JAVA_OPTIONS

- URL 書き換えを無効にする。これによって、セッション ID が URL にエンコーディングされ、クッキーがブラウザで無効の場合にセッション トラッキングが実行さないようにする。デフォルトは\ ``true``\ である。(\ ``jsessionId``\ をブラウザのURLに出力しないため。)

`projectName-web/src/main/webapp/WEB-INF/weblogic.xml`

.. code-block:: xml

    <session-descriptor>
        <url-rewriting-enabled>false</url-rewriting-enabled>
    </session-descriptor>


BASIC認証
================================================================================

- WebLogicはデフォルトの状態では、リクエストにAuthorizationヘッダが付いていると、WebLogicのBASIC認証機能が作動してしまう。そのため、Webアプリケーション側でBASIC認証を設定する必要がある場合は、WLSTコンソールからWebLogicのセキュリティ設定を変更してBASIC認証をオフに設定する必要がある。

WLSTコンソールの起動

.. code-block:: none

    $ source <WL_HOME>/server/bin/setWLSEnv.sh
    $ java weblogic.WLST

WLSTコマンドを実行して、BASIC認証をオフに設定

.. code-block:: none

    wls:/offline> connect('<ユーザー名>', '<パスワード>', 't3://<管理ホスト>:<管理ポート>')
    wls:/<ドメイン名>/serverConfig/> edit()
    wls:/<ドメイン名>/edit/> startEdit()
    wls:/<ドメイン名>/edit/ !> cd('/SecurityConfiguration/mydomain')
    wls:/<ドメイン名>/edit/SecurityConfiguration/mydomain !> cmo.setEnforceValidBasicAuthCredentials(false)
    wls:/<ドメイン名>/edit/SecurityConfiguration/mydomain !> save()
    wls:/<ドメイン名>/edit/SecurityConfiguration/mydomain !> validate()
    wls:/<ドメイン名>/edit/SecurityConfiguration/mydomain !> showChanges()
    wls:/<ドメイン名>/edit/SecurityConfiguration/mydomain !> activate()
    wls:/<ドメイン名>/edit/SecurityConfiguration/mydomain> exit()


Java Required Files(JRF)について
================================================================================

- TERASOLUNA Server Frameworkでは、JRFを有効にしていない状態のWebLogicで検証している。（Oracle Fusion Middleware InfrastructureやOracle JdeveloperをインストールしないでOracle WebLogic Serverのみをインストールする。）

.. note::

   JRFライブラリをロードすると、Webアプリケーションのデプロイ時に\ ``java.lang.ClassNotFoundException: org.apache.xpath.XPath at weblogic.utils.classloaders.GenericClassLoader.findLocalClass(GenericClassLoader.java:357)``\ という例外がスローされる可能性がある。


SOAPクライアントのタイムアウトの設定について
================================================================================

- WebLogicでSOAPクライアントのタイムアウトを設定するには\ ``JaxWsPortProxyFactoryBean``\のカスタムプロパティに対して\ ``value-type``\属性で\ ``Integer``\型を指定する必要がある。プロパティに\ ``value-type``\属性を指定しなかった場合、WebLogicのJAX-WS実装ライブラリが\ ``String``\型から\ ``Integer``\型へのキャストを試みて失敗し、\ ``org.springframework.remoting.RemoteAccessException``\が発生する。

実装方法については開発ガイドラインの `タイムアウトの設定 <http://terasolunaorg.github.io/guideline/5.4.1.RELEASE/ja/ArchitectureInDetail/WebServiceDetail/SOAP.html#id14>`_ を参照されたい。