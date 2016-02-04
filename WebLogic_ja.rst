WebLogicを利用する際の注意点
********************************************************************************

.. list-table:: 確認環境のバージョン情報
    :widths: 20 20 20 20 20
    :header-rows: 1

    * - terasoluan-gfw
      - OS
      - Java
      - WebLogic
      - RDBMS
      - Browser
    * - 5.1.0.RELEASE
      - CentOS 6.5
      - OracleJDK 8u65
      - WebLogic 12.2.1
      - Oracle 12.1.0.2.0
      - Firefox ESR 38 (38.3.0)

weblogic.xmlの追加
================================================================================

- Web アプリケーションで利用する\ ``WEB-INF``\ ディレクトリ内のクラスが、システム クラスローダにロードされるクラスよりも優先してロードするために以下の設定をする。WebLogicにはWebLogicのlibディレクトリにアプリケーションで利用するライブラリが格納されており、アプリケーションで利用設定しているライブラリと競合してエラーとなるため、以下の設定が必要である。

:file:`projectName-web/src/main/webapp/WEB-INF/weblogic.xml`

.. code-block:: xml

    <container-descriptor>
        <prefer-web-inf-classes>true</prefer-web-inf-classes>
    </container-descriptor>

.. warning::

   \ ``<prefer-web-inf-classes>true</prefer-web-inf-classes>``\ を設定するとWebアプリケーションのデプロイ時に\ ``java.lang.ClassCastException: antlr.CommonToken cannot be cast to antlr.Token``\ というエラーが出てしまうため、WebLogicの\ ``setDomainEnv.sh``\ の\ ``JAVA_OPTIONS``\ にパラメータ\ ``-DANTLR_USE_DIRECT_CLASS_LOADING=true``\ の追加が必要である。

- URL 書き換えを有効にする。これによって、セッション ID が URL にエンコーディングされ、クッキーがブラウザで無効の場合にセッション トラッキングが実行さないようにする。デフォルトは\ ``true``\ である。(\ ``jsessionId``\ をブラウザのURLに出力しないため。)

:file:`projectName-web/src/main/webapp/WEB-INF/weblogic.xml`

.. code-block:: xml

    <session-descriptor>
        <url-rewriting-enabled>false</url-rewriting-enabled>
    </session-descriptor>


BASIC認証
================================================================================

- アプリケーションにBASIC認証を設定すると、アプリケーションだけでなく、WebLogicも認証を求めてくるため認証に失敗する。そのため、WSLTコンソールからWebLogicのセキュリティ設定を変更してBASIC認証をオフに設定する必要がある。

WSLTコンソールの起動

.. code-block:: none

    source <WebLogic_HOME>/server/bin/setWLSEnv.sh
    java weblogic.WLST

WSLTコマンドを実行して、BASIC認証をオフに設定

.. code-block:: none

    connect('weblogic', 'weblogic0', 't3://localhost:7001')
    edit()
    startEdit()
    cd('/SecurityConfiguration/mydomain')
    cmo.setEnforceValidBasicAuthCredentials(false)
    save()
    validate()
    showChanges()
    activate()
    exit()


