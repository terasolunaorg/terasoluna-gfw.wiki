WebLogicを利用する際の注意点
********************************************************************************

weblogic.xmlの追加
================================================================================

- Web アプリケーションで利用する\ ``WEB-INF``\ ディレクトリ内のクラスが、システム クラスローダにロードされるクラスよりも優先してロードするために以下の設定をする。WebLogicにはWebLogicのlibディレクトリにアプリケーションで利用するライブラリが格納されており、アプリケーションで利用設定しているライブラリと競合してエラーとなるため、以下の設定が必要である。

:file:`projectName-web/src/main/webapp/WEB-INF/weblogic.xml`

.. code-block:: xml

    <container-descriptor>
        <prefer-web-inf-classes>false</prefer-web-inf-classes>
        <prefer-application-packages>
            <package-name>org.hibernate.validator.*</package-name>
            <package-name>javax.validation.*</package-name>
            <package-name>org.joda.*</package-name>
            <package-name>org.slf4j.*</package-name>
        </prefer-application-packages>
        <!-- for use JPA -->
        <prefer-application-resources>
            <resource-name>META-INF/services/javax.persistence.spi.PersistenceProvider</resource-name>
        </prefer-application-resources>
    </container-descriptor>

.. note::

   \ ``<prefer-web-inf-classes>false</prefer-web-inf-classes>``\ はデフォルト\ ``false``\ だが、\ ``prefer-application-packages``\ また\ ``prefer-application-resources``\ を使用するためには、\ ``prefer-web-inf-classes``\ を明示的に\ ``false``\ に設定する必要があるので注意すること。

- URL 書き換えを有効にする。これによって、セッション ID が URL にエンコーディングされ、クッキーがブラウザで無効の場合にセッション トラッキングが実行さないようにする。デフォルトは\ ``true``\ である。(\ ``jsessionId``\ をブラウザのURLに出力しないため。)

:file:`projectName-web/src/main/webapp/WEB-INF/weblogic.xml`

.. code-block:: xml

    <session-descriptor>
        <url-rewriting-enabled>false</url-rewriting-enabled>
    </session-descriptor>


ファイルアップロードではcommons-fileuploadを利用すること
================================================================================

- \ ``servlet3``\ を利用した\ ``multipart``\ を使用している同一\ ``form``\ 内で他の文字列フィールドから日本語文字列を取得すると文字化けする。

"foo.txt"をアップロードし、同じ\ ``Form``\ クラスのコメントのフィールドに

.. code-block:: text

    "確認画面遷移時に一時ディレクトリへ仮アップロードを行う。\n\n\nその後、確認画面でアップロードボタンを押下すると、アップロードしたファイルがデータベースに登録されます。"

を設定すると取得時には

.. code-block:: text

    "c￠oea?c?≫e?￠e?・c§≫a??a?≪a，€a??a??a?￡a?￢a?￣a??a?aa?，a≫Ra?￠a??a??a?-a??a??a??e!?a??a€?\n\n\na??a?Ra??a€?c￠oea?c?≫e?￠a?§a?￠a??a??a?-a??a??a??a??a?3a??a??a，?a??a??a?¨a€?a?￠a??a??a?-a??a??a??a??a??a?!a??a?≪a??a??a??a??a??a??a?1a?≪c?≫e?2a??a??a??a??a€?"

となり、文字化けをしている。

マルチバイトの扱いに関するWebLogicの問題である。

commons-fileuploadの利用
--------------------------------------------------------------------------------

1. \ ``commons-fileupload``\ を利用するために\ ``pom.xml``\ にdependencyを追加する。
 
:file:`projectName-web/pom.xml`
 
.. code-block:: xml
 
    <!-- == Begin commons fileupload == -->
    <dependency>
        <groupId>commons-fileupload</groupId>
        <artifactId>commons-fileupload</artifactId>
    </dependency>
    <!-- == End commons fileupload == -->
 
2. \ ``web.xml``\ に\ ``commons-fileupload``\ を利用するため設定を追加

:file:`projectName-web/src/main/webapp/WEB-INF/web.xml`

.. code-block:: xml

    <filter>
        <filter-name>MultipartFilter</filter-name>
        <filter-class>org.springframework.web.multipart.support.MultipartFilter</filter-class>
        <init-param>
            <param-name>multipartResolverBeanName</param-name>
            <param-value>multipartResolver</param-value>
        </init-param>
    </filter>
    <filter-mapping>
        <filter-name>MultipartFilter</filter-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>


3. \ ``commons-fileupload``\ を利用するための設定
 
:file:`projectName-web/src/main/resources/META-INF/spring/applicationContext.xml`
 
.. code-block:: xml
 
    <bean id="multipartResolver"
        class="org.springframework.web.multipart.commons.CommonsMultipartResolver">
        <!-- about header size + filesize for WebLogic size -->
        <property name="maxUploadSize" value="#{${file.upload.request.header.size}+#{${file.upload.request.body.size}}" />
        <property name="maxInMemorySize" value = "#{${file.upload.memory.size}}" />
    </bean>

- \ ``maxUploadSize``\ はアップロードするファイルサイズの上限である。

 - \ ``file.upload.request.body.size``\ でファイルサイズの上限を指定。（byte指定）
 - \ ``file.upload.request.header.size``\ は環境によって変わるため、環境に合わせて変更すること。

- \ ``maxInMemorySize``\ は指定したサイズを超えた場合に一時ディレクトリにファイルを順次出力する。（ファイルアップロードの1リクエストで使用するメモリサイズの指定）（header含むサイズ）

 - \ ``file.upload.memory.size``\ に指定すること。（byte指定）
