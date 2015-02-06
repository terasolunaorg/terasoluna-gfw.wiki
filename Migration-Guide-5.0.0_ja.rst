1.0.x から 5.0.0 への移行について
================================================================================

.. only:: html

 .. contents:: 目次
    :depth: 2
    :local:

5.0.0 での主な変更点
--------------------------------------------------------------------------------

5.0.0 での主な移行における懸念事項は以下の通り。

* Spring Framework 4.1を適用した。
* Spring Security 3.2を適用した。
* 新機能としてMyBatis 3.2をサポートした。
* 依存関係のバージョン管理の為にSpring IO Platform 1.1を適用した。
* Spring IO Platform以外のlibraryを更新した。
* common libraryのバグを修正した。
* common libraryを改善した。
* 5.0.0のblank projectを提供した。
* blank projectを改善した。

Spring Framework 4.1の適用
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.0.0ではSpring Framework 4.1.4.RELEASEを適用した。

1.0.x(Spring Framework 3.2.x)からの移行における懸念事項は以下の通り。

* Jackson 1.xは未サポート。
*  ``ViewResolver`` のXML namespaceが追加された。
* RESTful Web Serviceの為に ``@RestController`` がアノテーションとして追加された。

 .. note:: **MyBatis 2.xのサポートについて**

    MyBatis 2.xはSpring Framework 4では未サポートなので、
    5.0.0では3rd patryのlibrary( ``spring-orm-ibatis`` )として提供されている。

その他詳細な修正内容については、下記のSpring Framework Reference Documentationを参照されたい。

* `New Features and Enhancements in Spring Framework 4.0 <http://docs.spring.io/spring/docs/4.1.4.RELEASE/spring-framework-reference/html/new-in-4.0.html>`_
* `New Features and Enhancements in Spring Framework 4.1 <http://docs.spring.io/spring/docs/4.1.4.RELEASE/spring-framework-reference/html/new-in-4.1.html>`_


Spring Security 3.2の適用
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.0.0ではSpring Security 3.2.5.RELEASEを適用した。

1.0.x(Spring Security 3.1.xとSpring Security 3.2-RC版のCSRF対策機能)からの移行における懸念事項は以下の通り。

* CSRF対策機能が改善された。
* WEBセキュリティ強化機能がHTTPヘッダーに追加された。
* Spring MVCと統合する為、``@AuthenticationPrincipal`` が追加された。
* ``CsrfRequestDataValueProcessor`` のAPI仕様が変更された。
* Spring MVC 4と統合する為、``CsrfRequestDataValueProcessor`` が改善された。

 .. note:: **1.0.xのCSRF対策機能について**

    1.0.xでは、Spring Security 3.2-RC版のCSRF対策機能が施された。

その他詳細な修正内容については、下記のSpring Security Referenceを参照されたい。

* `What's new in Spring Security 3.2 <http://docs.spring.io/spring-security/site/docs/3.2.5.RELEASE/reference/htmlsingle/#new>`_

MyBatis 3.2のサポート
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.0.0ではデータベースアクセスの新機能としてMyBatis 3.2.8をサポートした。

1.0.xからの移行における懸念事項は以下の通り。

* MyBatis3のMaven artifact(``org.tarasoluna.gfw：tarasoluna-GFW-mybatis3``)が追加された。

 .. note:: **org.tarasoluna.gfw:tarasoluna-gfw-mybatis3について**

    5.0.0では、 ``org.tarasoluna.gfw:tarasoluna-gfw-mybatis3`` は依存libraryであり、他の設定ではクラスファイルを提供されない。

Spring IO Platform 1.1 の適用
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.0.0では依存関係のバージョン管理の為にSpring IO Platform 1.1を適用した。

1.0.xからの移行における懸念事項は以下の通り。

* Jacksonが1.9.7から2.4.4に更新された。
* Apache Tilesが2.2.2から3.0.5に更新された。
* Hibernate Validatorが4.3.1.Finalから5.1.3.Finalに更新された。(Bean Validationが1.0から1.1に更新された。)
* Joda-Timeが2.2から2.5に更新された。
* Apache Commons DBCPが1.2.2.patch_DBCP264_DBCP372から2.0.1に更新された。
* Hibernate ORMが4.2.3.Finalから4.3.7.Finalに更新された。(Java Persistence APIが2.0から2.1に更新された)

Spring IO Platform以外のlibraryの更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.0.0ではいくつかのlibraryが更新された。

1.0.xからの移行における検討事項は特にない。

* Dozerが5.4.0から5.5.1に更新された。

common libraryのバグ修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.0.0ではcommon library 1.0.1.RELEASEの以下のバグを修正した。

* [\ `#16 <https://github.com/terasolunaorg/terasoluna-gfw/issues/16>`_\ ] default message code in ``@ExistInCodeList`` is not standard form
* [\ `#148 <https://github.com/terasolunaorg/terasoluna-gfw/issues/148>`_\ ] ``QueryEscapeUtils`` does not work on Oracle 11g Release2(11.2) later
* [\ `#149 <https://github.com/terasolunaorg/terasoluna-gfw/issues/149>`_\ ] ``f:u()`` (EL Function) perform wrong encoding for query parameter
* [\ `#167 <https://github.com/terasolunaorg/terasoluna-gfw/issues/167>`_\ ] Modify CompositeRequestDataValueProcessor
* [\ `#256 <https://github.com/terasolunaorg/terasoluna-gfw/issues/256>`_\ ] ``ValidationMessages.properties`` should not be included in terasoluna-gfw-common

common libraryの改善
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.0.0ではcommon libraryを以下の改善をした。

* [\ `#13 <https://github.com/terasolunaorg/terasoluna-gfw/issues/13>`_\ ] When clicked current page link of pagination, pagination request is submitted
* [\ `#14 <https://github.com/terasolunaorg/terasoluna-gfw/issues/14>`_\ ] When clicked disabled page link of pagination, moved the top in current page
* [\ `#24 <https://github.com/terasolunaorg/terasoluna-gfw/issues/24>`_\ ] Support the ``ResultMessages.warning()`` as new message type (``ResultMessages.warn()`` is deprecated)
* [\ `#25 <https://github.com/terasolunaorg/terasoluna-gfw/issues/25>`_\ ] Support the enum as ``CodeList`` feature
* [\ `#137 <https://github.com/terasolunaorg/terasoluna-gfw/issues/137>`_\ ] Remove implementation of ``HttpSessionBindingListener`` from ``HttpSessionEventLoggingListener``
* [\ `#216 <https://github.com/terasolunaorg/terasoluna-gfw/issues/216>`_\ ] Modify ``RequestDataValueProcessor`` 's implementation classes to work on the Spring 3 and 4 both
* [\ `#224 <https://github.com/terasolunaorg/terasoluna-gfw/issues/224>`_\ ] Separate Joda-Time

5.0.0のblank projectの提供
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.0.0では以下のblank projectを提供した。

* `Maven Multiple Projects (Maven archetype) <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank>`_ (for actual development)
* `Maven Single Project (Maven archetype) <https://github.com/terasolunaorg/terasoluna-gfw-web-blank>`_
* `Maven Single Project (Zip file) <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/tag/5.0.0.RELEASE>`_
* `Eclipse WTP Project with dependency libraries (Zip file) <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/tag/5.0.0.RELEASE>`_

O/R Mapperは以下から生成(ダウンロード)されたい。

* JPA
* MyBatis3 (**New type from 5.0.0**)
* MyBatis2
* Not depends on O/R Mapper (Single Project only)

blank projectの改善
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.0.0ではblank projectに以下の改善した。

.. note::

    detail write at later


|

移行手順
--------------------------------------------------------------------------------

移行手順は以下の通り。

 .. note:: **Legend**

    | **Required** : 必須手順
    | **Required by case** : 条件付き必須手順
    | **Optional** : 推奨手順
    | **-** : 必要なし

**[全般]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - Step
      - Procedure
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - 1.
      - 依存libraryを更新する。
      - **Required**
      - **Required**
      - **Required**

**[Spring Framework]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - Step
      - Procedure
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - 2.
      -  ``ViewResolver`` のXML namespaceを使用する設定に修正する。
      - Optional
      - Optional
      - Optional
    * - 3.
      -  ``@RestController`` を使用するようにアプリケーションを修正する。
      - Optional
      - Optional
      - Optional

**[Spring Security]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - Step
      - Procedure
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - 4.
      -  ``CsrfRequestDataValueProcessor`` の設定を修正する。
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 5.
      - CSRF(``<sec:csrf>``)のXML namespaceを使用する設定に修正する。
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 6.
      -  ``AccessDeniedHandler`` の設定を修正する。
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 7.
      - ログアウトリクエストにて ``POST`` メソッドに修正する。
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 8.
      -  ``GET`` メソッドを使用している場合、 ``<form:from>`` タグにJSPを修正する。
      - Optional
      - Optional
      - Optional
    * - 9.
      -  ``@AuthenticationPrincipal`` を使用するようにアプリケーションを修正する。
      - Optional
      - Optional
      - Optional
    * - 10.
      -  ``<sec:csrfInput>`` タグを使用するようにJSPを修正する。
      - Optional
      - Optional
      - Optional
    * - 11.
      -  ``<sec:csrfMetaTags >`` タグを使用するようにJSPを修正する。
      - Optional
      - Optional
      - Optional

**[Jackson]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - Step
      - Procedure
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - 12.
      - Jackson 2.4を使用する設定に更新する。
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 13.
      - Jackson 2.4を使用するようにアプリケーションを修正する。
      - **Required by case**
      - **Required by case**
      - **Required by case**

**[Tiles]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - Step
      - Procedure
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - 14.
      - Tiles 3.0用の ``ViewResolver`` を使用する設定に修正する。
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 15.
      - Tiles 3.0を使用する為にtiles設定ファイルを修正する。
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 16.
      - JSPのtaglibをTiles 3.0用に修正する。
      - **Required by case**
      - **Required by case**
      - **Required by case**

**[Bean Validation(Hibernate Validator)]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - Step
      - Procedure
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - 17.
      -  ``ValidationMessages.properties`` でdefault messagesをOverrideする。
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 18.
      - Bean Validationの非推奨APIを置き換える。
      - **Required by case**
      - **Required by case**
      - **Required by case**

**[Joda Time]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - Step
      - Procedure
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - 19.
      - Joda Timeの非推奨APIを置き換える。
      - **Required by case**
      - **Required by case**
      - **Required by case**

**[Commons DBCP]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - Step
      - Procedure
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - 20.
      - BasicDataSourceのApache Commons DBCP 2を置き換える。
      - **Required by case**
      - **Required by case**
      - **Required by case**

**[Common Library]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - Step
      - Procedure
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - 21.
      -  ``f:u()`` の仕様変更を適用する。
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 22.
      -  ``@ExistInCodeList`` の仕様変更を適用する。
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 23.
      -  ``CompositeRequestDataValueProcessor`` の仕様変更を適用する。
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - 24.
      -  ``ResultMessages.warning()`` を使用するようにアプリケーションを修正する。
      - Optional
      - Optional
      - Optional

|

[Step 1] 依存libraryの更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

TERASOLUNA Server Framework for JavaのCommon Libraryと依存libraryを更新する。

.. tabularcolumns:: |p{0.35\linewidth}|p{0.25\linewidth}|p{0.25\linewidth}|p{0.15\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 35 25 25 15

    * - Library Name
      - From version
      - To version
      - Remarks
    * - TERASOLUNA Server Framework for Java Common Library
      - 1.0.x.RELEASE
      - **5.0.0.RELEASE**
      -
    * - Spring Framework
      - 3.2.x.RELEASE
      - **4.1.4.RELEASE**
      -
    * - Spring Data Commons
      - 1.6.4.RELEASE
      - **1.9.1.RELEASE**
      -
    * - Spring Security
      - 3.1.4.RELEASE
      - **3.2.5.RELEASE**
      -
    * - Hibernate
      - 4.2.3.Final
      - **4.3.7.Final**
      -
    * - Hibernate Commons Annotations
      - 4.0.2.Final
      - **4.0.5.Final**
      -
    * - Java Persistence API 2.0
      - 1.0.1.Final
      - \-
      - Changed
    * - Java Persistence API 2.1
      - \-
      - **1.0.0.Final**
      - Changed
    * - Javassist
      - 3.15.0-GA
      - **3.18.1-GA**
      -
    * - Java Annotation Indexer
      - \-
      - **1.1.0.Final**
      - Added
    * - JBoss Logging I18n Annotations
      - \-
      - **1.2.0.Final**
      - Added
    * - Java Transaction API 1.1
      - 1.0.1.Final
      - \-
      - Changed
    * - Java Transaction API 1.2
      - \-
      - **1.0.0.Final**
      - Changed
    * - Spring Data JPA
      - 1.4.3.RELEASE
      - **1.7.1.RELEASE**
      -
    * - MyBatis 3
      - \-
      - **3.2.8**
      - Added
    * - MyBatis Spring
      - \-
      - **1.2.2**
      - Added
    * - AspectJ
      - 1.7.4
      - **1.8.4**
      -
    * - Logback
      - 1.0.13
      - **1.1.2**
      -
    * - SLF4J
      - 1.7.5
      - **1.7.8**
      -
    * - Jackson
      - 1.9.7
      - **2.4.4**
      -
    * - Bean Validation API
      - 1.0.0.GA
      - **1.1.0.Final**
      -
    * - Hibernate Validator
      - 4.3.1.Final
      - **5.1.3.Final**
      -
    * - JBoss Logging 3
      - 3.1.0.GA
      - **3.1.3.GA**
      -
    * - Apache Commons BeanUtils
      - 1.8.3
      - **1.9.2**
      -
    * - Dozer
      - 5.4.0
      - **5.5.1**
      -
    * - Apache Commons Lang
      - 3.1
      - **3.3.2**
      -
    * - Joda Time
      - 2.2
      - **2.5**
      -
    * - Jadira Usertype
      - 3.0.0.GA
      - **3.2.0.GA**
      -
    * - Apache Commons DBCP
      - 1.2.2.patch_DBCP264
        _DBCP372
      - **2.0.1**
      -
    * - Apache Commons Pool
      - 1.6
      - **2.2**
      -
    * - Commons Digester
      - 2.0
      - **2.1**
      -
    * - Tiles
      - 2.2.2
      - **3.0.5**
      -
    * - Tiles Autotag Core
      - \-
      - **1.1.0**
      - Added
    * - Tiles Request
      - \-
      - **1.0.6**
      - Added
    * - Guava
      - 13.0.1
      - **17.0**
      -
    * - Spring ORM for ibatis
      - \-
      - **4.1.4_ibatis**
      - Added

|

**[対応レベル]**

この対応は必須。

|

Maven Multiple Projectsの場合
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

この `mvn archetype <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank>`_
を使用して生成したプロジェクトの更新手順はこちらの方法を使用する。

親プロジェクトのpomファイルを更新する。
(``$YOUR_MULTIPLE_PROJECT_ROOT/pom.xml``)

.. code-block:: xml

    <!-- omitted -->
    <parent>
        <groupId>org.terasoluna.gfw</groupId>
        <artifactId>terasoluna-gfw-parent</artifactId>
        <version>5.0.0.RELEASE</version> <!-- ### Need to edit ### -->
    </parent>
    <!-- omitted -->

|

Maven Single Projectの場合
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
この `mvn archetype <https://github.com/terasolunaorg/terasoluna-gfw-web-blank>`_
を使用して生成したプロジェクト、もしくは
`release
site <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/tag/>`_
からダウンロードしたプロジェクトの更新手順はこちらの方法を使用する。

プロジェクトのpomファイルを更新する。(``$YOUR_SINGLE_PROJECT/pom.xml``)

.. code-block:: xml

    <!-- omitted -->
    <parent>
        <groupId>org.terasoluna.gfw</groupId>
        <artifactId>terasoluna-gfw-parent</artifactId>
        <version>5.0.0.RELEASE</version> <!-- ### Need to edit ### -->
    </parent>
    <!-- omitted -->

|

Eclipse WTP Projectの場合
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
この `release site <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/tag/>`_
からEclipse WTP project用にダウンロードしたプロジェクトの更新手順はこちらの方法を使用する。

更新手順については :ref:`Eclipse WTP Projectを使っている場合のlibraryの更新<Migration-Guide-5.0.0-Appendix-UpdateLibrariesForUsingEclipseWTPProject>` を参照されたい。

|

[Step 2] ViewResolverのXML namespaceを使用する設定に修正する。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Framework 4.1の新機能として追加された ``ViewResolver`` のXML namespaceを使用することを推奨する。

**[対応レベル]**

この対応は推奨の為、必要に応じて対応すること。

**[推奨する対応内容]**

以下の通り、修正する。

*  ``<mvc:view-resolvers>`` タグを使用する。
*  ``<mvc:tiles-configurer>`` タグを使用する。

以下の何れかのファイルを修正する。

* ``$YOUR_MULTIPLE_PROJECT_ROOT/xxx-web/src/main/resources/META-INF/spring/spring-mvc.xml``
* ``$YOUR_SINGLE_PROJECT/src/main/resources/META-INF/spring/spring-mvc.xml``
* ``$YOUR_ECLIPSE_WTP_PROJECT/src/main/resources/META-INF/spring/spring-mvc.xml``

.. code-block:: xml

    <mvc:view-resolvers>
        <mvc:bean-name />
        <mvc:tiles />
        <mvc:jsp prefix="/WEB-INF/views/" />
    </mvc:view-resolvers>

    <mvc:tiles-configurer>
        <mvc:definitions location="/WEB-INF/tiles/tiles-definitions.xml" />
    </mvc:tiles-configurer>

**[旧バージョン(参考)]**

.. code-block:: xml

    <bean class="org.springframework.web.servlet.view.BeanNameViewResolver">
        <property name="order" value="0" />
    </bean>

    <bean
        class="org.springframework.web.servlet.view.tiles3.TilesViewResolver">
        <property name="order" value="1" />
    </bean>

    <bean id="viewResolver"
        class="org.springframework.web.servlet.view.InternalResourceViewResolver">
        <property name="prefix" value="/WEB-INF/views/" />
        <property name="suffix" value=".jsp" />
        <property name="order" value="2" />
    </bean>

    <bean class="org.springframework.web.servlet.view.tiles3.TilesConfigurer">
        <property name="definitions">
            <list>
                <value>/WEB-INF/tiles/tiles-definitions.xml</value>
            </list>
        </property>
    </bean>


|

[Step 3]  ``@RestController`` を使用するようにアプリケーションを修正する。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

REST API(RESTful Web Service)を開発する場合、 ``@Controller`` の代わりにSpring Framework 4.1の新機能として追加された ``@RestController`` を使用することを推奨する。

**[対応レベル]**

この対応は推奨の為、必要に応じて対応すること。

**[推奨する対応内容]**

``@Controller`` の代わりに ``@RestController`` を使用するように修正する。
``@RestController`` を使用する場合、 ``@ResponseBody`` を省略することが出来る。

.. code-block:: java

    @RequestMapping("members")
    @RestController // ### Need to specify instead of @Controller ###
    public class MemberRestController {

        @RequestMapping(value = "{memberId}", method = RequestMethod.GET)
        @ResponseStatus(HttpStatus.OK)
        public MemberResource getMember( // ### Can omit @ResponseBody ###
                  @PathVariable("memberId") String memberId) {
            // ...
        }

    }

**[旧バージョン(参考)]**

.. code-block:: java

    @RequestMapping("members")
    @Controller
    public class MemberRestController {

        @RequestMapping(value = "{memberId}", method = RequestMethod.GET)
        @ResponseStatus(HttpStatus.OK)
        @ResponseBody
        public MemberResource getMember(
                  @PathVariable("memberId") String memberId) {
            // ...
        }

    }


|

[Step 4]  ``CsrfRequestDataValueProcessor`` の設定を修正する。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Securityの向上の為に、 ``CsrfRequestDataValueProcessor`` の仕様を変更した。
具体的な内容は以下の通り。

* createメソッド(factoryメソッド)が削除された。

**[対応レベル]**

以下を満たす場合、対応すること。

*  ``CsrfRequestDataValueProcessor`` を使用している。

**[対応内容]**

``CsrfRequestDataValueProcessor`` のbean定義から ``factory-method`` を削除する。

以下の何れかのファイルを修正する。

* ``$YOUR_MULTIPLE_PROJECT_ROOT/xxx-web/src/main/resources/META-INF/spring/spring-mvc.xml``
* ``$YOUR_SINGLE_PROJECT/src/main/resources/META-INF/spring/spring-mvc.xml``
* ``$YOUR_ECLIPSE_WTP_PROJECT/src/main/resources/META-INF/spring/spring-mvc.xml``

.. code-block:: xml

    <bean id="requestDataValueProcessor"
        class="org.terasoluna.gfw.web.mvc.support.CompositeRequestDataValueProcessor">
        <constructor-arg>
            <util:list>
                <!-- ### Need to edit(remove factory-method="create") ### -->
                <bean
                    class="org.springframework.security.web.servlet.support.csrf.CsrfRequestDataValueProcessor" />
                <!-- ... -->
            </util:list>
        </constructor-arg>
    </bean>


**[5.0.0以降無効な設定(参考)]**

.. code-block:: xml

    <bean id="requestDataValueProcessor"
        class="org.terasoluna.gfw.web.mvc.support.CompositeRequestDataValueProcessor">
        <constructor-arg>
            <util:list>
                <bean
                    class="org.springframework.security.web.servlet.support.csrf.CsrfRequestDataValueProcessor"
                    factory-method="create" />
                <!-- ... -->
            </util:list>
        </constructor-arg>
    </bean>

|

[Step 5] CSRF(``<sec:csrf>``)のXML namespaceを使用する設定に修正する。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Spring Security 3.2の新機能として追加されたCSRF対策のXML namespaceを使用することを推奨する。

**[対応レベル]**

以下を満たす場合、対応すること。

* Spring SecurityのCSR対策を使用している。

**[対応内容]**

``<sec:csrf>`` を使用するように修正する。
``<sec:csrf>`` を使用すると以下のCSRF対策が有効になる。

* ``HttpSessionCsrfTokenRepository``
* ``CsrfFilter``
* ``CsrfAuthenticationStrategy``

以下の何れかのファイルを修正する。

* ``$YOUR_MULTIPLE_PROJECT_ROOT/xxx-web/src/main/resources/META-INF/spring/spring-security.xml``
* ``$YOUR_SINGLE_PROJECT/src/main/resources/META-INF/spring/spring-security.xml``
* ``$YOUR_ECLIPSE_WTP_PROJECT/src/main/resources/META-INF/spring/spring-security.xml``

.. code-block:: xml

    <sec:http auto-config="true" use-expressions="true">
        <!-- ... -->
        <sec:csrf /> <!-- ### Need to modify ### -->
        <!-- ... -->
    </sec:http>

\

 .. note::

    詳細はガイドラインのCSRF対策を参照。(`English <http://terasolunaorg.github.io/guideline/5.0.0.RELEASE/en/Security/CSRF.html>`_ または `Japanese <http://terasolunaorg.github.io/guideline/5.0.0.RELEASE/ja/Security/CSRF.html>`_).

**[旧バージョン(参考)]**

e.g ) blank project(1.0.x)の設定

.. code-block:: xml

    <sec:http auto-config="true" use-expressions="true">
        <sec:custom-filter ref="csrfFilter" before="LOGOUT_FILTER"/>
        <!-- ... -->
        <sec:session-management session-authentication-strategy-ref="sessionAuthenticationStrategy" />
    </sec:http>

    <bean id="csrfTokenRepository"
        class="org.springframework.security.web.csrf.HttpSessionCsrfTokenRepository" />

    <bean id="csrfFilter" class="org.springframework.security.web.csrf.CsrfFilter">
        <constructor-arg index="0" ref="csrfTokenRepository" />
        <property name="accessDeniedHandler">
            <bean
                class="org.springframework.security.web.access.AccessDeniedHandlerImpl">
                <property name="errorPage" value="/WEB-INF/views/common/error/csrfTokenError.jsp" />
            </bean>
        </property>
    </bean>

    <bean id="sessionAuthenticationStrategy"
        class="org.springframework.security.web.authentication.session.CompositeSessionAuthenticationStrategy">
        <constructor-arg index="0">
            <list>
                <bean
                    class="org.springframework.security.web.authentication.session.SessionFixationProtectionStrategy" />
                <bean
                    class="org.springframework.security.web.csrf.CsrfAuthenticationStrategy">
                    <constructor-arg index="0"
                        ref="csrfTokenRepository" />
                </bean>
            </list>
        </constructor-arg>
    </bean>

|

[Step 6] AccessDeniedHandlerの設定を修正する。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. note::

    ガイドラインに記載されている方法が最適なのかちょっと怪しい。（気がしている・・）

    セッション管理との連携する時に別の設定方法がありそうなので、
    そこを見極めた上で以降ガイドを記載する。

|

[Step 7] ログアウトリクエストにて ``POST`` メソッドに修正する。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Securityの向上の為に、ログアウト動作を変更した。
具体的な内容は以下の通り。

* ログアウトリクエストにて ``POST`` メソッドを使用する。


**[対応レベル]**

以下を満たす場合、対応すること。

* Spring SecurityのCSR対策を使用している。
* ログアウトリクエストにて ``GET`` メソッドを使用している。

**[対応内容]**

ログアウトリクエストを送信するHTMLやJSPファイルを ``POST`` メソッドに修正する。

|

[Step 8] ``GET`` メソッドを使用している場合、 ``<form:from>`` タグにJSPを修正する。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Security 3.2やSpring Framework 4.xにて ``<form:from method="GET">`` を使用している場合、CSRFトークンが自動出力されないように改善した。

**[対応レベル]**

この対応は推奨の為、以下の全てを満たす場合、必要に応じて対応すること。

* Spring SecurityのCSR対策を使用している。
*  ``GET`` メソッドにて、HTMLの ``<form>`` タグと ``<spring:nestedPath>`` タグを組み合わせて使用している。

**[対応内容]**

``GET`` メソッドの使用箇所を ``<form:from method="GET">`` に修正する。

.. code-block:: jsp


    <!-- ### Need to modify ### -->
    <form:form method="GET" modelAttribute="xxxForm" action="...">
        <%-- ... --%>
    </form:form>

\

 .. note::

    Spring Frameworkの ``<form:form>`` のmethod属性を省略すると、 ``POST`` メソッドが適応される。

**[旧バージョン(参考)]**

.. code-block:: jsp

    <form method="GET" action="...">
        <spring:nestedPath path="xxxForm">
            <%-- ... --%>
        </spring:nestedPath>
    </form>

または

.. code-block:: jsp

    <form action="...">
        <spring:nestedPath path="xxxForm">
            <%-- ... --%>
        </spring:nestedPath>
    </form>

\

 .. note::

    HTMLの ``<form>`` のmethod属性を省略すると、 ``GET`` メソッドが適応される。

|

[Step 9] ``@AuthenticationPrincipal`` を使用するようにアプリケーションを修正する。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Controllerクラスで ``UserDetails`` を使用している場合、Spring Security 3.2の新機能として追加された ``AuthenticationPrincipal`` を使用することを推奨する。

**[対応レベル]**

この対応は推奨の為、必要に応じて対応すること。

**[対応内容]**

``<mvc:argument-resolvers>`` タグの子要素に ``AuthenticationPrincipalArgumentResolver`` を追加する。


以下の何れかのファイルを修正する。

* ``$YOUR_MULTIPLE_PROJECT_ROOT/xxx-web/src/main/resources/META-INF/spring/spring-mvc.xml``
* ``$YOUR_SINGLE_PROJECT/src/main/resources/META-INF/spring/spring-mvc.xml``
* ``$YOUR_ECLIPSE_WTP_PROJECT/src/main/resources/META-INF/spring/spring-mvc.xml``

.. code-block:: xml

    <mvc:annotation-driven>
        <mvc:argument-resolvers>
            <!-- ... -->
            <!-- ### Need to add ### -->
            <bean
                class="org.springframework.security.web.bind.support.AuthenticationPrincipalArgumentResolver" />
        </mvc:argument-resolvers>
    </mvc:annotation-driven>

Controllerクラスではメソッド引数として、 ``org.springframework.security.core.userdetails.UserDetails`` クラスと ``@AuthenticationPrincipal`` アノテーションを指定する。

.. code-block:: java

    @RequestMapping(method = RequestMethod.GET)
    public String view(
            @AuthenticationPrincipal CustomUserDetails userDetails, // ### Need to modify ###
            Model model) {
        // ...
    }

**[旧バージョン(参考)]**

.. code-block:: java

    @RequestMapping(method = RequestMethod.GET)
    public String view(Principal principal, Model model) {
        Authentication authentication = (Authentication) principal;
        CustomUserDetails userDetails = (CustomUserDetails) authentication.getPrincipal();
        // ...
    }

|

[Step 10] ``<sec:csrfInput>`` タグを使用するようにJSPを修正する。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring security 3.2では、 CSRFトークンがhiddenパラメータで出力される ``<sec:csrfInput>`` タグが使用出来る。

**[対応レベル]**

この対応は推奨の為、以下の全てを満たす場合、必要に応じて対応すること。

* Spring SecurityのCSR対策を使用している。
* JSPに ``<form:form>`` タグを使用しないで、CSRFトークンを出力するロジックを使用している。

**[対応内容]**

``<sec:csrfInput>`` を使用するように修正する。

.. code-block:: jsp

    <form method="POST" action="...">
        <%-- ... --%>
        <sec:csrfInput />
    </form>

**[旧バージョン(参考)]**

.. code-block:: jsp

    <form method="POST" action="...">
        <%-- ... --%>
        <input type="hidden" name="${f:h(_csrf.parameterName)}" value="${f:h(_csrf.token)}"/>
    </form>

|

[Step 11] ``<sec:csrfMetaTags >`` タグを使用するようにJSPを修正する。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring security 3.2では、 ``<meta>`` としてCSRFトークンを出力する ``<sec:csrfMetaTags>`` を使用出来る。

**[対応レベル]**

この対応は推奨の為、以下の全てを満たす場合、必要に応じて対応すること。

* Spring SecurityのCSR対策を使用している。
* JSPに ``<meta>`` タグでCSRFトークンを出力するロジックを使用している。

**[対応内容]**

``<sec:csrfMetaTags>`` を使用するように修正する。

.. code-block:: jsp

    <head>
        <sec:csrfMetaTags />
    </head>

\

 .. note:: **<meta>タグのname属性について**

    ``<sec:csrfMetaTags>`` を使用する場合、 ``<meta>`` タグのname属性に注意すること。( ``<sec:csrfMetaTags>`` で出力するタグは以下の通り)

     .. code-block:: jsp

        <meta name="_csrf_parameter" content="_csrf" />
        <meta name="_csrf_header" content="X-CSRF-TOKEN" />
        <meta name="_csrf" content="102fbad9-7d4f-42d2-a506-6a47120b5f36" />

    Javascriptで違ったnameを使用している場合、修正する必要がある。

**[旧バージョン(参考)]**

.. code-block:: jsp

    <head>
        <meta name="_csrf_parameter" content="${f:h(_csrf.parameterName)}" />
        <meta name="_csrf_header" content="${f:h(_csrf.headerName)}"/>
        <meta name="_csrf" content="${f:h(_csrf.token)}"/>
    </head>


|

[Step 12] Jackson 2.4を使用する設定に更新する。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Framework 4.1ではJackson 1.xはサポートしていない。
その為、Jacksonを使用する場合、Jackson 2.4を使用する設定に修正する必要がある。

**[対応レベル]**

以下を満たす場合、対応すること。

* ``<mvc:message-converters>`` タグの子要素 ``MappingJacksonHttpMessageConverter`` をカスタマイズして使用している。

**[対応内容]**

以下の通り、修正する。

* ``HttpMessageConverter`` のクラス名を変更する。
* Jackson APIのパッケージ名を変更する。

以下の何れかのファイルを修正する。

* ``$YOUR_MULTIPLE_PROJECT_ROOT/xxx-web/src/main/resources/META-INF/spring/spring-mvc.xml``
* ``$YOUR_SINGLE_PROJECT/src/main/resources/META-INF/spring/spring-mvc.xml``
* ``$YOUR_ECLIPSE_WTP_PROJECT/src/main/resources/META-INF/spring/spring-mvc.xml``

.. code-block:: xml

    <bean id="jsonMessageConverter"
        class="org.springframework.http.converter.json.MappingJackson2HttpMessageConverter"> <!-- ### Need to edit ### -->
        <property name="objectMapper">
            <bean id="objectMapper" class="com.fasterxml.jackson.databind.ObjectMapper"> <!-- ### Need to edit ### -->
                <property name="dateFormat">
                    <bean class="com.fasterxml.jackson.databind.util.StdDateFormat" /> <!-- ### Need to edit ### -->
                </property>
            </bean>
        </property>
        <!-- ... -->
    </bean>

    <mvc:annotation-driven>
        <mvc:message-converters register-defaults="false">
            <ref bean="jsonMessageConverter" />
        </mvc:message-converters>
        <!-- ... -->
    </mvc:annotation-driven>

\

 .. note::

    **他のプロパティを定義している場合、必要に応じて修正すること。**

**[5.0.0以降無効な設定(参考)]**

.. code-block:: xml

    <bean id="jsonMessageConverter"
        class="org.springframework.http.converter.json.MappingJacksonHttpMessageConverter">
        <property name="objectMapper">
            <bean id="objectMapper" class="org.codehaus.jackson.map.ObjectMapper">
                <property name="dateFormat">
                    <bean class="org.codehaus.jackson.map.util.StdDateFormat" />
                </property>
            </bean>
        </property>
        <!-- ... -->
    </bean>

    <mvc:annotation-driven>
        <mvc:message-converters register-defaults="false">
            <ref bean="jsonMessageConverter" />
        </mvc:message-converters>
        <!-- ... -->
    </mvc:annotation-driven>

|

[Step 13]Jackson 2.4を使用するようにアプリケーションを修正する。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Spring Framework 4.1ではJackson 1.xはサポートしていない。
その為、Jacksonを使用する場合、Jackson 2.4を使用するようにアプリケーションを修正する必要がある。

**[対応レベル]**

以下の何れかを満たす場合、対応すること。

* Jackson 1.xをカスタマイズしたアノテーションを使用している。
* Jackson 1.xのインターフェースを実装、または継承している。

ガイドラインに記載されている変更内容は以下の通り。

* パッケージ名を変更する。

 .. note::

    Root packageは以下の通り。

    * 1.x : ``org.codehaus``
    * 2.4 : ``com.fasterxml``

    サブパッケージ構成も色々変更されている。

    For examples,

    * ``org.codehaus.jackson.map.ObjectMapper`` -> ``com.fasterxml.jackson.databind.ObjectMapper``
    * ``org.codehaus.jackson.map.util.StdDateFormat`` -> ``com.fasterxml.jackson.databind.util.StdDateFormat``
    * more ...

* ``@JsonSerialize.include`` の代わりに、``@JsonInclude`` アノテーションを使用する。(``@JsonSerialize.include`` は非推奨)

  **[対応内容]**

  .. code-block:: java

      @JsonInclude(JsonInclude.Include.NON_NULL) // ### Need to change ###
      private String password;

  **[非推奨(参考)]**

  .. code-block:: java

      @JsonSerialize(include = Inclusion.NON_NULL)
      private String password;

|

[Step 14] Tiles 3.0用の ``ViewResolver`` を使用する設定に修正する。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

5.0.0では、依存関係のバージョン管理の為にSpring IO Platform 1.1.0.RELEASEを適用した。
その為Tilesは3.0に更新されたので、Tilesを使う場合、Tiles 3.0を使用する設定に修正する必要がある。

**[対応レベル]**

以下を満たす場合、対応すること。

* ``TilesViewResolver`` を使用している。

**[推奨する対応内容]**

Tiles 3.0を使用するように修正する。
``<mvc:tiles>`` タグや ``<mvc:tiles-configurer>`` タグを使用することを推奨する。

以下の何れかのファイルを修正する。

* ``$YOUR_MULTIPLE_PROJECT_ROOT/xxx-web/src/main/resources/META-INF/spring/spring-mvc.xml``
* ``$YOUR_SINGLE_PROJECT/src/main/resources/META-INF/spring/spring-mvc.xml``
* ``$YOUR_ECLIPSE_WTP_PROJECT/src/main/resources/META-INF/spring/spring-mvc.xml``

.. code-block:: xml

    <mvc:view-resolvers>
        <!-- ... -->
        <mvc:tiles /> <!-- ### Need to replace ### -->
        <!-- ... -->
    </mvc:view-resolvers>

    <!-- ### Need to replace ### -->
    <mvc:tiles-configurer>
        <mvc:definitions location="/WEB-INF/tiles/tiles-definitions.xml" />
    </mvc:tiles-configurer>

**[旧バージョン(参考)]**

.. code-block:: xml

    <bean
        class="org.springframework.web.servlet.view.tiles3.TilesViewResolver">
        <property name="order" value="1" />
    </bean>

    <bean class="org.springframework.web.servlet.view.tiles3.TilesConfigurer">
        <property name="definitions">
            <list>
                <value>/WEB-INF/tiles/tiles-definitions.xml</value>
            </list>
        </property>
    </bean>

**[5.0.0以降無効な設定(参考)]**

.. code-block:: xml

    <bean
        class="org.springframework.web.servlet.view.tiles2.TilesViewResolver">
        <property name="order" value="1" />
    </bean>

    <bean class="org.springframework.web.servlet.view.tiles2.TilesConfigurer">
        <property name="definitions">
            <list>
                <value>/WEB-INF/tiles/tiles-definitions.xml</value>
            </list>
        </property>
    </bean>

|

[Step 15] Tiles 3.0を使用する為にtiles設定ファイルを修正する。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

5.0.0では、依存関係のバージョン管理の為にSpring IO Platform 1.1.0.RELEASEを適用した。
その為Tilesは3.0に更新されたので、Tilesを使う場合、dtdファイルをTiles 3.0を使用する設定に修正する必要がある。

**[対応レベル]**

以下の全てを満たす場合、対応すること。

* ``TilesViewResolver`` を使用している。

**[対応内容]**

dtdファイルをTiles 3.0を使用するように修正する。

以下の何れかのファイルを修正する。

* ``$YOUR_MULTIPLE_PROJECT_ROOT/xxx-web/src/main/webapp/META-INF/tiles/tiles-definitions.xml``
* ``$YOUR_SINGLE_PROJECT/src/main/webapp/META-INF/tiles/tiles-definitions.xml``
* ``$YOUR_ECLIPSE_WTP_PROJECT/src/main/webapp/META-INF/tiles/tiles-definitions.xml``

.. code-block:: xml

    <?xml version="1.0" encoding="UTF-8" ?>
    <!DOCTYPE tiles-definitions PUBLIC
       "-//Apache Software Foundation//DTD Tiles Configuration 3.0//EN"
       "http://tiles.apache.org/dtds/tiles-config_3_0.dtd"> <!-- ### Need to edit ### -->

    <tiles-definitions>
        <!-- ... -->
    </tiles-definitions>

**[5.0.0以降無効な設定(参考)]**

.. code-block:: xml

    <?xml version="1.0" encoding="UTF-8" ?>
    <!DOCTYPE tiles-definitions PUBLIC
       "-//Apache Software Foundation//DTD Tiles Configuration 2.1//EN"
       "http://tiles.apache.org/dtds/tiles-config_2_1.dtd">

    <tiles-definitions>
        <!-- ... -->
    </tiles-definitions>


|

[Step 16] JSPのtaglibをTiles 3.0用に修正する。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

5.0.0では、依存関係のバージョン管理の為にSpring IO Platform 1.1.0.RELEASEを適用した。
その為Tilesは3.0に更新されたので、Tilesを使う場合、JSPのtaglibをTiles 3.0を使用する設定に修正する必要がある。

**[対応レベル]**

以下の全てを満たす場合、対応すること。

* ``TilesViewResolver`` を使用している。
* ``<tiles:useAttribute>`` タグを使用している。

**[対応内容]**

``tags-tiles-extras`` をtaglibに追加する。

以下の何れかのファイルを修正する。

* ``$YOUR_MULTIPLE_PROJECT_ROOT/xxx-web/src/main/webapp/META-INF/views/common/include.jsp``
* ``$YOUR_SINGLE_PROJECT/src/main/webapp/META-INF/views/common/include.jsp``
* ``$YOUR_ECLIPSE_WTP_PROJECT/src/main/webapp/META-INF/views/common/include.jsp``

.. code-block:: jsp

    <%-- ... --%>
    <%@ taglib uri="http://tiles.apache.org/tags-tiles" prefix="tiles"%>
    <%@ taglib uri="http://tiles.apache.org/tags-tiles-extras" prefix="tilesx"%> <!-- ### Need to add ### -->
    <%-- ... --%>

JSPを新しいJSPタグ ``<tilesx:useAttribute>`` に修正する。

.. code-block:: jsp

    <%-- ... --%>
    <tilesx:useAttribute id="cssList" name="cssList" classname="java.util.List" /> <!-- ### Need to edit ### -->
    <%-- ... --%>

**[5.0.0以降無効な設定(参考)]**

.. code-block:: jsp

    <%-- ... --%>
    <tiles:useAttribute id="cssList" name="cssList" classname="java.util.List" />
    <%-- ... --%>

|

[Step 17] ``ValidationMessages.properties`` でdefault messagesをOverrideする。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.0.0では、依存関係のバージョン管理の為にSpring IO Platform 1.1.0.RELEASEを適用した。
その為、Hibernate Validatorは5.1に更新された。

Hibernate Validator 5.1には以下の変更か、default messageにバグがある。

* ``@DecimalMax`` メッセージ定義の変更した。(Expression Languageを使用するように修正)
* ``@DecimalMin`` メッセージ定義の変更した。(Expression Languageを使用するように修正)
* 新しいメッセージ定義を追加した。
* 新しいメッセージ定義にはバグがある。(`HV-949 <https://hibernate.atlassian.net/browse/HV-949>`_)

**[対応レベル]**

以下の何れかを満たす場合、対応すること。

* ``@javax.validation.constraints.DecimalMax`` を使用している。
* ``@javax.validation.constraints.DecimalMin`` を使用している。
* 移行後の新しいメッセージ定義を使用する。

**[対応内容]**

以下を実施する。

* 4.3と 5.1に違いを確認する。
* application messagesとの違いを対応する。
* 新しいアノテーションか ``@CreditCardNumber`` を使用している場合、メッセージ定義を修正する。

以下の何れかのファイルを修正する。(ファイルがない場合は追加する)

* ``$YOUR_MULTIPLE_PROJECT_ROOT/xxx-web/src/main/resources/ValidationMessages.properties``
* ``$YOUR_SINGLE_PROJECT/src/main/resources/ValidationMessages.properties``
* ``$YOUR_ECLIPSE_WTP_PROJECT/src/main/resources/ValidationMessages.properties``

|

[Step 18] Bean Validationの非推奨APIを置き換える。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.0.0では、依存関係のバージョン管理の為にSpring IO Platform 1.1.0.RELEASEを適用した。
その為、Bean Validationは1.1に更新された。

Bean Validation 1.1はいくつかのAPIが非推奨となった。
その為、それらのAPIを使用している場合、Bean Validation 1.1から追加されたAPIに修正する必要がある。

**[対応レベル]**

以下の何れかを満たす場合、対応すること。

* ``javax.validation.ConstraintValidatorContext.ConstraintViolationBuilder.addNode(String)`` を使用している。
* ``javax.validation.ConstraintValidatorContext.ConstraintViolationBuilder.NodeBuilderDefinedContext.addNode(String)`` を使用している。
* ``javax.validation.ConstraintValidatorContext.ConstraintViolationBuilder.NodeBuilderCustomizableContext.addNode(String)`` を使用している。
* ``javax.validation.ConstraintValidatorContext.ConstraintViolationBuilder.NodeContextBuilder.addNode(String)`` を使用している。

**[対応内容]**

Bean Validation 1.1から追加されたAPI(``addPropertyNode``, ``addBeanNode``, ``addParameterNode``)に置き換える。
非推奨となったAPIの詳細は `こちら <http://docs.jboss.org/hibernate/beanvalidation/spec/1.1/api/deprecated-list.html>`_ を参照。


|

[Step 19] Joda Timeの非推奨APIを置き換える。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.0.0では、依存関係のバージョン管理の為にSpring IO Platform 1.1.0.RELEASEを適用した。
その為、Joda Timeは2.5に更新された。

Joda Time 2.5はいくつかのAPIが非推奨となった。
その為、それらのAPIを使用している場合、別の方法を使用するようにアプリケーションを変更する必要がある。

**[対応レベル]**

以下を満たす場合、対応すること。

* ``org.joda.time.DateMidnight`` を使用している。

**[対応内容 (タイムゾーンを必要としない場合)]**

``org.joda.time.LocalDate`` を使用する。

.. code-block:: java

    LocalDate currentLocalDate  = new LocalDate();

**[対応内容 (タイムゾーンが必要の場合)]**

タイムゾーンの開始時刻が取得できる ``org.joda.time.DateTime`` の ``org.joda.time.DateTime.withTimeAtStartOfDay()`` を使用する。

.. code-block:: java

    DateTime currentDateTimeAtStartOfDay = new DateTime().withTimeAtStartOfDay();

**[非推奨(参考)]**

.. code-block:: java

    DateMidnight currentDateMidnight = new DateMidnight();

|

[Step 20] BasicDataSourceのApache Commons DBCP 2を置き換える。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.0.0では、依存関係のバージョン管理の為にSpring IO Platform 1.1.0.RELEASEを適用した。
その為、Apache Commons DBCPは2.0に更新された。

**[対応レベル]**

以下を満たす場合、対応すること。

* DataSourceに ``org.apache.commons.dbcp.BasicDataSource`` を使用している。

**[対応内容]**

以下の通り、修正する。

* ``BasicDataSource`` のパッケージ名を ``org.apache.commons.dbcp`` から ``org.apache.commons.dbcp2`` に修正する。
* idle状態とactive状態の同時接続数を設定するプロパティ名を ``maxActive`` から ``maxTotal`` に変更する。
* connection poolからexceptionをスローするまでの最大wait時間(ミリ秒)を設定するプロパティ名を ``maxWait`` から ``maxWaitMillis`` に変更する。

以下の何れかのファイルを修正する。

* $YOUR_MULTIPLE_PROJECT_ROOT/xxx-env/src/main/resources/META-INF/spring/xxx-env.xml
* $YOUR_SINGLE_PROJECT/src/main/resources/META-INF/spring/xxx-env.xml
* $YOUR_ECLIPSE_WTP_PROJECT/src/main/resources/META-INF/spring/xxx-env.xml

.. code-block:: xml

    <bean id="realDataSource" class="org.apache.commons.dbcp2.BasicDataSource"
        destroy-method="close"> <!-- ### Need to edit ### -->
        <property name="driverClassName" value="${database.driverClassName}" />
        <property name="url" value="${database.url}" />
        <property name="username" value="${database.username}" />
        <property name="password" value="${database.password}" />
        <property name="defaultAutoCommit" value="false" />
        <property name="maxTotal" value="${cp.maxActive}" /> <!-- ### Need to edit ### -->
        <property name="maxIdle" value="${cp.maxIdle}" />
        <property name="minIdle" value="${cp.minIdle}" />
        <property name="maxWaitMillis" value="${cp.maxWait}" /> <!-- ### Need to edit ### -->
    </bean>

\

 .. note::

    **以下のプロパティを使用した場合、必要に応じて修正する**

    * ``removeAbandoned`` を使用している場合、 ``removeAbandonedOnBorrow`` または ``removeAbandonedOnMaintenance`` または両方を使用する。


**[5.0.0以降無効な設定(参考)]**

.. code-block:: xml

    <bean id="realDataSource" class="org.apache.commons.dbcp.BasicDataSource"
        destroy-method="close">
        <property name="driverClassName" value="${database.driverClassName}" />
        <property name="url" value="${database.url}" />
        <property name="username" value="${database.username}" />
        <property name="password" value="${database.password}" />
        <property name="defaultAutoCommit" value="false" />
        <property name="maxActive" value="${cp.maxActive}" />
        <property name="maxIdle" value="${cp.maxIdle}" />
        <property name="minIdle" value="${cp.minIdle}" />
        <property name="maxWait" value="${cp.maxWait}" />
    </bean>

|

[Step 21] ``f:u()`` の仕様変更を適用する。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.0.0では、バグ修正の為 ``f:u()`` の仕様を変更した。
バグの詳細は `GitHub issues#149 <https://github.com/terasolunaorg/terasoluna-gfw/issues/149>`_ を参照のこと。
この仕様変更で、クエリパラメータに間違ったURLエンコードを行う問題を改修した。

 .. note::

    1.0.1まで ``f:u()`` はURIをエンコードするEL関数だった。(e.g. ``http://localhost:8080/path?param=value#fragment``).

**[対応レベル]**

以下の何れかを満たす場合、対応すること。

* URIのエンコードを使用している。

**[対応内容]**

以下のJSPタグを使うように修正する。

* ``<c:url>``
* ``<spring:url>``
* 作成したカスタムEL関数かカスタムタグライブラリー

|

[Step 22] ``@ExistInCodeList`` の仕様変更を適用する。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.0.0では、バグ修正の為 ``@ExistInCodeList`` のメッセージキーの定義を変更した。
バグの詳細は `GitHub issues#16 <https://github.com/terasolunaorg/terasoluna-gfw/issues/16>`_ を参照のこと。

**[対応レベル]**

以下を満たす場合、対応すること。

* ``@ExistInCodeList`` のdefault messagesをOverrideしている。

**[対応内容]**

``@ExistInCodeList`` のメッセージキーに ``.message`` を追加する。

以下の何れかのファイルを修正する。

* ``$YOUR_MULTIPLE_PROJECT_ROOT/xxx-web/src/main/resources/ValidationMessages.properties``
* ``$YOUR_SINGLE_PROJECT/src/main/resources/ValidationMessages.properties``
* ``$YOUR_ECLIPSE_WTP_PROJECT/src/main/resources/ValidationMessages.properties``

.. code-block:: properties

    org.terasoluna.gfw.common.codelist.ExistInCodeList.message = Custom message for your application

**[5.0.0以降無効な設定(参考)]**

.. code-block:: properties

    org.terasoluna.gfw.common.codelist.ExistInCodeList = Custom message for your application

|

[Step 23] ``CompositeRequestDataValueProcessor`` の仕様変更を適用する。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.0.0では、バグ修正の為 ``CompositeRequestDataValueProcessor#getExtraHiddenFields(HttpServletRequest)`` の仕様を変更した。
バグの詳細は `GitHub issues#167 <https://github.com/terasolunaorg/terasoluna-gfw/issues/167>`_ を参照のこと。

|

[Step 24] ``ResultMessages.warning()`` を使用するようにアプリケーションを修正する。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

|

Appendix
--------------------------------------------------------------------------------

.. _Migration-Guide-5.0.0-Appendix-UpdateLibrariesForUsingEclipseWTPProject:

Eclipse WTP Projectを使っている場合のlibraryの更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

`release site <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/tag/>`_ からダウンロードされたEclipse WTP projectの更新手順は以下の通り。

 .. note:: **Legend**

    | **[Table Header]**

    | **Non** : Blank project for none O/R Mapper
    | **JPA** : Blank project for JPA
    | **MB2** : Blank project for MyBatis 2

    | **[Marks]**

    | \* : 対応対象

[Step 1]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
`Eclipse WTP Project of 5.0.0.RELEASE <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/tag/5.0.0.RELEASE>`_ からダウンロードする。

[Step 2]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
Eclipseが起動している場合、Eclipseを終了する。

[Step 3]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
``$YOUR_ECLIPSE_WTP_PROJECT/src/main/webapp/WEB-INF/lib`` のjarファイルを更新する(削除して追加する)。

.. tabularcolumns:: |p{0.25\linewidth}|p{0.30\linewidth}|p{0.30\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 25 30 30 5 5 5

    * - Library Name
      - Delete File
      - Add File
      - Non
      - JPA
      - MB2
    * - TERASOLUNA Server Framework for Java Common Library
      - terasoluna-gfw-common-1.0.x.RELEASE.jar
      - terasoluna-gfw-common-5.0.0.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-web-1.0.x.RELEASE.jar
      - terasoluna-gfw-web-5.0.0.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-security-core-1.0.x.RELEASE.jar
      - terasoluna-gfw-security-core-5.0.0.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-security-web-1.0.x.RELEASE.jar
      - terasoluna-gfw-security-web-5.0.0.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-jpa-1.0.x.RELEASE.jar
      - terasoluna-gfw-jpa-5.0.0.RELEASE.jar
      -
      - \*
      -
    * -
      - terasoluna-gfw-mybatis2-1.0.x.RELEASE.jar
      - terasoluna-gfw-mybatis2-5.0.0.RELEASE.jar
      -
      -
      - \*
    * - Spring Framework
      - spring-aop-3.2.x.RELEASE.jar
      - spring-aop-4.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-aspects-3.2.x.RELEASE.jar
      - spring-aspects-4.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-beans-3.2.x.RELEASE.jar
      - spring-beans-4.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-context-3.2.x.RELEASE.jar
      - spring-context-4.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-context-support-3.2.x.RELEASE.jar
      - spring-context-support-4.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-core-3.2.x.RELEASE.jar
      - spring-core-4.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-expression-3.2.x.RELEASE.jar
      - spring-expression-4.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-jdbc-3.2.x.RELEASE.jar
      - spring-jdbc-4.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-orm-3.2.x.RELEASE.jar
      - spring-orm-4.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-tx-3.2.x.RELEASE.jar
      - spring-tx-4.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-web-3.2.x.RELEASE.jar
      - spring-web-4.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-webmvc-3.2.x.RELEASE.jar
      - spring-webmvc-4.1.4.RELEASE.jar
      - \*
      - \*
      - \*
    * - Spring Data Commons
      - spring-data-commons-1.6.4.RELEASE.jar
      - spring-data-commons-1.9.1.RELEASE.jar
      - \*
      - \*
      - \*
    * - Spring Security
      - spring-security-acl-3.1.4.RELEASE.jar
      - spring-security-acl-3.2.5.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-config-3.1.4.RELEASE.jar
      - spring-security-config-3.2.5.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-core-3.1.4.RELEASE.jar
      - spring-security-core-3.2.5.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-taglibs-3.1.4.RELEASE.jar
      - spring-security-taglibs-3.2.5.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-web-3.1.4.RELEASE.jar
      - spring-security-web-3.2.5.RELEASE.jar
      - \*
      - \*
      - \*
    * - Hibernate
      - hibernate-core-4.2.3.Final.jar
      - hibernate-core-4.3.7.Final.jar
      -
      - \*
      -
    * -
      - hibernate-entitymanager-4.2.3.Final.jar
      - hibernate-entitymanager-4.3.7.Final.jar
      -
      - \*
      -
    * - Hibernate Commons Annotations
      - hibernate-commons-annotations-4.0.2.Final.jar
      - hibernate-commons-annotations-4.0.5.Final.jar
      -
      - \*
      -
    * - Java Persistence API 2.0
      - hibernate-jpa-2.0-api-1.0.1.Final.jar
      - \-
      -
      - \*
      -
    * - Java Persistence API 2.1
      - \-
      - hibernate-jpa-2.1-api-1.0.0.Final.jar
      -
      - \*
      -
    * - Javassist
      - javassist-api-3.15.0-GA.jar
      - javassist-api-3.18.1-GA.jar
      -
      - \*
      -
    * - Java Annotation Indexer
      - \-
      - jandex-1.1.0.Final.jar
      -
      - \*
      -
    * - JBoss Logging I18n Annotations
      - \-
      - jboss-logging-annotations-1.2.0.Final.jar
      -
      - \*
      -
    * - Java Transaction API 1.1
      - jboss-transaction-api_1.1_spec-1.0.1.Final.jar
      - \-
      -
      - \*
      -
    * - Java Transaction API 1.2
      - \-
      - jboss-transaction-api_1.2_spec-1.0.0.Final.jar
      -
      - \*
      -
    * - Spring Data JPA
      - spring-data-jpa-1.4.3.RELEASE.jar
      - spring-data-jpa-1.7.1.RELEASE.jar
      -
      - \*
      -
    * - AspectJ
      - aspectjrt-1.7.4.jar
      - aspectjrt-1.8.4.jar
      - \*
      - \*
      - \*
    * -
      - aspectjweaver-1.7.4.jar
      - aspectjweaver-1.8.4.jar
      - \*
      - \*
      - \*
    * - Logback
      - logback-classic-1.0.13.jar
      - logback-classic-1.1.2.jar
      - \*
      - \*
      - \*
    * -
      - logback-core-1.0.13.jar
      - logback-core-1.1.2.jar
      - \*
      - \*
      - \*
    * - SLF4J
      - jcl-over-slf4j-1.7.5.jar
      - jcl-over-slf4j-1.7.8.jar
      - \*
      - \*
      - \*
    * -
      - slf4j-api-1.7.5.jar
      - slf4j-api-1.7.8.jar
      - \*
      - \*
      - \*
    * - Jackson
      - jackson-core-asl-1.9.7.jar
      - \-
      - \*
      - \*
      - \*
    * -
      - jackson-mapper-asl-1.9.7.jar
      - \-
      - \*
      - \*
      - \*
    * -
      - \-
      - jackson-annotations-2.4.4.jar
      - \*
      - \*
      - \*
    * -
      - \-
      - jackson-core-2.4.4.jar
      - \*
      - \*
      - \*
    * -
      - \-
      - jackson-databind-2.4.4.jar
      - \*
      - \*
      - \*
    * -
      - \-
      - jackson-datatype-joda-2.4.4.jar
      - \*
      - \*
      - \*
    * - Bean Validation API
      - validation-api-1.0.0.GA.jar
      - validation-api-1.1.0.Final.jar
      - \*
      - \*
      - \*
    * - Hibernate Validator
      - hibernate-validator-4.3.1.Final.jar
      - hibernate-validator-5.1.3.Final.jar
      - \*
      - \*
      - \*
    * - JBoss Logging 3
      - jboss-logging-3.1.0.GA.jar
      - jboss-logging-3.1.3.GA.jar
      - \*
      - \*
      - \*
    * - Apache Commons BeanUtils
      - commons-beanutils-1.8.3.jar
      - commons-beanutils-1.9.2.jar
      - \*
      - \*
      - \*
    * - Dozer
      - dozer-5.4.0.jar
      - dozer-5.5.1.jar
      - \*
      - \*
      - \*
    * -
      - \-
      - dozer-spring-5.5.1.jar
      - \*
      - \*
      - \*
    * - Apache Commons Lang
      - commons-lang3-3.1.jar
      - commons-lang3-3.3.2.jar
      - \*
      - \*
      - \*
    * - Joda Time
      - joda-time-2.2.jar
      - joda-time-2.5.jar
      - \*
      - \*
      - \*
    * - Jadira Usertype
      - usertype.core-3.0.0.GA.jar
      - usertype.core-3.2.0.GA.jar
      -
      - \*
      -
    * -
      - usertype.spi-3.0.0.GA.jar
      - usertype.spi-3.2.0.GA.jar
      -
      - \*
      -
    * - Apache Commons DBCP
      - commons-dbcp-1.2.2
        .patch_DBCP264_DBCP372.jar
      - commons-dbcp2-2.0.1.jar
      - \*
      - \*
      - \*
    * - Apache Commons Pool
      - commons-pool-1.6.jar
      - commons-pool2-2.2.jar
      - \*
      - \*
      - \*
    * - Commons Digester
      - commons-digester-2.0.jar
      - commons-digester-2.1.jar
      - \*
      - \*
      - \*
    * - Tiles
      - tiles-api-2.2.2.jar
      - tiles-api-3.0.5.jar
      - \*
      - \*
      - \*
    * -
      - tiles-core-2.2.2.jar
      - tiles-core-3.0.5.jar
      - \*
      - \*
      - \*
    * -
      - tiles-jsp-2.2.2.jar
      - tiles-jsp-3.0.5.jar
      - \*
      - \*
      - \*
    * -
      - tiles-servlet-2.2.2.jar
      - tiles-servlet-3.0.5.jar
      - \*
      - \*
      - \*
    * -
      - tiles-template-2.2.2.jar
      - tiles-template-3.0.5.jar
      - \*
      - \*
      - \*
    * - Tiles Autotag Core
      - \-
      - tiles-autotag-core-runtime-1.1.0.jar
      - \*
      - \*
      - \*
    * - Tiles Request
      - \-
      - tiles-request-servlet-1.0.6.jar
      - \*
      - \*
      - \*
    * -
      - \-
      - tiles-request-api-1.0.6.jar
      - \*
      - \*
      - \*
    * -
      - \-
      - tiles-request-jsp-1.0.6.jar
      - \*
      - \*
      - \*
    * - Guava
      - guava-13.0.1.jar
      - guava-17.0.jar
      - \*
      - \*
      - \*
    * - Spring ORM for ibatis
      - spring-orm-ibatis
      - 4.1.4_ibatis
      -
      -
      - \*

[Step 4]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
``$YOUR_ECLIPSE_WTP_PROJECT/src/main/webapp/WEB-INF/libsrc`` のsource jarファイルを更新する(削除して追加する)。

.. tabularcolumns:: |p{0.25\linewidth}|p{0.30\linewidth}|p{0.30\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 25 30 30 5 5 5

    * - Library Name
      - Delete File
      - Add File
      - Non
      - JPA
      - MB2
    * - TERASOLUNA Server Framework for Java Common Library
      - terasoluna-gfw-common-1.0.x.RELEASE-sources.jar
      - terasoluna-gfw-common-5.0.0.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-web-1.0.x.RELEASE-sources.jar
      - terasoluna-gfw-web-5.0.0.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-security-core-1.0.x.RELEASE-sources.jar
      - terasoluna-gfw-security-core-5.0.0.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-security-web-1.0.x.RELEASE-sources.jar
      - terasoluna-gfw-security-web-5.0.0.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-jpa-1.0.x.RELEASE-sources.jar
      - terasoluna-gfw-jpa-5.0.0.RELEASE-sources.jar
      -
      - \*
      -
    * -
      - terasoluna-gfw-mybatis2-1.0.x.RELEASE-sources.jar
      - terasoluna-gfw-mybatis2-5.0.0.RELEASE-sources.jar
      -
      -
      - \*
    * - Spring Framework
      - spring-aop-3.2.x.RELEASE-sources.jar
      - spring-aop-4.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-aspects-3.2.x.RELEASE-sources.jar
      - spring-aspects-4.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-beans-3.2.x.RELEASE-sources.jar
      - spring-beans-4.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-context-3.2.x.RELEASE-sources.jar
      - spring-context-4.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-context-support-3.2.x.RELEASE-sources.jar
      - spring-context-support-4.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-core-3.2.x.RELEASE-sources.jar
      - spring-core-4.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-expression-3.2.x.RELEASE-sources.jar
      - spring-expression-4.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-jdbc-3.2.x.RELEASE-sources.jar
      - spring-jdbc-4.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-orm-3.2.x.RELEASE-sources.jar
      - spring-orm-4.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-tx-3.2.x.RELEASE-sources.jar
      - spring-tx-4.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-web-3.2.x.RELEASE-sources.jar
      - spring-web-4.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-webmvc-3.2.x.RELEASE-sources.jar
      - spring-webmvc-4.1.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Spring Data Commons
      - spring-data-commons-1.6.4.RELEASE-sources.jar
      - spring-data-commons-1.9.1.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Spring Security
      - spring-security-acl-3.1.4.RELEASE-sources.jar
      - spring-security-acl-3.2.5.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-config-3.1.4.RELEASE-sources.jar
      - spring-security-config-3.2.5.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-core-3.1.4.RELEASE-sources.jar
      - spring-security-core-3.2.5.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-taglibs-3.1.4.RELEASE-sources.jar
      - spring-security-taglibs-3.2.5.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-web-3.1.4.RELEASE-sources.jar
      - spring-security-web-3.2.5.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Hibernate
      - hibernate-core-4.2.3.Final-sources.jar
      - hibernate-core-4.3.7.Final-sources.jar
      -
      - \*
      -
    * -
      - hibernate-entitymanager-4.2.3.Final-sources.jar
      - hibernate-entitymanager-4.3.7.Final-sources.jar
      -
      - \*
      -
    * - Hibernate Commons Annotations
      - hibernate-commons-annotations-4.0.2.Final-sources.jar
      - hibernate-commons-annotations-4.0.5.Final-sources.jar
      -
      - \*
      -
    * - Java Persistence API 2.0
      - hibernate-jpa-2.0-api-1.0.1.Final-sources.jar
      - \-
      -
      - \*
      -
    * - Java Persistence API 2.1
      - \-
      - hibernate-jpa-2.1-api-1.0.0.Final-sources.jar
      -
      - \*
      -
    * - Javassist
      - javassist-api-3.15.0-GA-sources.jar
      - javassist-api-3.18.1-GA-sources.jar
      -
      - \*
      -
    * - Java Annotation Indexer
      - \-
      - jandex-1.1.0.Final-sources.jar
      -
      - \*
      -
    * - JBoss Logging I18n Annotations
      - \-
      - jboss-logging-annotations-1.2.0.Final-sources.jar
      -
      - \*
      -
    * - Java Transaction API 1.1
      - jboss-transaction-api_1.1_spec-1.0.1.Final-sources.jar
      - \-
      -
      - \*
      -
    * - Java Transaction API 1.2
      - \-
      - jboss-transaction-api_1.2_spec-1.0.0.Final-sources.jar
      -
      - \*
      -
    * - Spring Data JPA
      - spring-data-jpa-1.4.3.RELEASE-sources.jar
      - spring-data-jpa-1.7.1.RELEASE-sources.jar
      -
      - \*
      -
    * - AspectJ
      - aspectjrt-1.7.4-sources.jar
      - aspectjrt-1.8.4-sources.jar
      - \*
      - \*
      - \*
    * -
      - aspectjweaver-1.7.4-sources.jar
      - aspectjweaver-1.8.4-sources.jar
      - \*
      - \*
      - \*
    * - Logback
      - logback-classic-1.0.13-sources.jar
      - logback-classic-1.1.2-sources.jar
      - \*
      - \*
      - \*
    * -
      - logback-core-1.0.13-sources.jar
      - logback-core-1.1.2-sources.jar
      - \*
      - \*
      - \*
    * - SLF4J
      - jcl-over-slf4j-1.7.5-sources.jar
      - jcl-over-slf4j-1.7.8-sources.jar
      - \*
      - \*
      - \*
    * -
      - slf4j-api-1.7.5-sources.jar
      - slf4j-api-1.7.8-sources.jar
      - \*
      - \*
      - \*
    * - Jackson
      - jackson-core-asl-1.9.7-sources.jar
      - \-
      - \*
      - \*
      - \*
    * -
      - jackson-mapper-asl-1.9.7-sources.jar
      - \-
      - \*
      - \*
      - \*
    * -
      - \-
      - jackson-annotations-2.4.4-sources.jar
      - \*
      - \*
      - \*
    * -
      - \-
      - jackson-core-2.4.4-sources.jar
      - \*
      - \*
      - \*
    * -
      - \-
      - jackson-databind-2.4.4-sources.jar
      - \*
      - \*
      - \*
    * -
      - \-
      - jackson-datatype-joda-2.4.4-sources.jar
      - \*
      - \*
      - \*
    * - Bean Validation API
      - validation-api-1.0.0.GA-sources.jar
      - validation-api-1.1.0.Final-sources.jar
      - \*
      - \*
      - \*
    * - Hibernate Validator
      - hibernate-validator-4.3.1.Final-sources.jar
      - hibernate-validator-5.1.3.Final-sources.jar
      - \*
      - \*
      - \*
    * - JBoss Logging 3
      - jboss-logging-3.1.0.GA-sources.jar
      - jboss-logging-3.1.3.GA-sources.jar
      - \*
      - \*
      - \*
    * - Apache Commons BeanUtils
      - commons-beanutils-1.8.3-sources.jar
      - commons-beanutils-1.9.2-sources.jar
      - \*
      - \*
      - \*
    * - Dozer
      - dozer-5.4.0-sources.jar
      - dozer-5.5.1-sources.jar
      - \*
      - \*
      - \*
    * -
      - \-
      - dozer-spring-5.5.1-sources.jar
      - \*
      - \*
      - \*
    * - Apache Commons Lang
      - commons-lang3-3.1-sources.jar
      - commons-lang3-3.3.2-sources.jar
      - \*
      - \*
      - \*
    * - Joda Time
      - joda-time-2.2-sources.jar
      - joda-time-2.5-sources.jar
      - \*
      - \*
      - \*
    * - Jadira Usertype
      - usertype.core-3.0.0.GA-sources.jar
      - usertype.core-3.2.0.GA-sources.jar
      -
      - \*
      -
    * -
      - usertype.spi-3.0.0.GA-sources.jar
      - usertype.spi-3.2.0.GA-sources.jar
      -
      - \*
      -
    * - Apache Commons DBCP
      - commons-dbcp-1.2.2
        .patch_DBCP264_DBCP372-sources.jar
      - commons-dbcp2-2.0.1-sources.jar
      - \*
      - \*
      - \*
    * - Apache Commons Pool
      - commons-pool-1.6-sources.jar
      - commons-pool2-2.2-sources.jar
      - \*
      - \*
      - \*
    * - Commons Digester
      - commons-digester-2.0-sources.jar
      - commons-digester-2.1-sources.jar
      - \*
      - \*
      - \*
    * - Tiles
      - tiles-api-2.2.2-sources.jar
      - tiles-api-3.0.5-sources.jar
      - \*
      - \*
      - \*
    * -
      - tiles-core-2.2.2-sources.jar
      - tiles-core-3.0.5-sources.jar
      - \*
      - \*
      - \*
    * -
      - tiles-jsp-2.2.2-sources.jar
      - tiles-jsp-3.0.5-sources.jar
      - \*
      - \*
      - \*
    * -
      - tiles-servlet-2.2.2-sources.jar
      - tiles-servlet-3.0.5-sources.jar
      - \*
      - \*
      - \*
    * -
      - tiles-template-2.2.2-sources.jar
      - tiles-template-3.0.5-sources.jar
      - \*
      - \*
      - \*
    * - Tiles Autotag Core
      - \-
      - tiles-autotag-core-runtime-1.1.0-sources.jar
      - \*
      - \*
      - \*
    * - Tiles Request
      - \-
      - tiles-request-servlet-1.0.6-sources.jar
      - \*
      - \*
      - \*
    * -
      - \-
      - tiles-request-api-1.0.6-sources.jar
      - \*
      - \*
      - \*
    * -
      - \-
      - tiles-request-jsp-1.0.6-sources.jar
      - \*
      - \*
      - \*
    * - Guava
      - guava-13.0.1-sources.jar
      - guava-17.0-sources.jar
      - \*
      - \*
      - \*
    * - Spring ORM for ibatis
      - \-
      - spring-orm-ibatis-4.1.4_ibatis-sources.jar
      -
      -
      - \*

[Step 5]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
以下の全てのlibraryの参照を更新する。

*  ``$YOUR_ECLIPSE_WTP_PROJECT/.classpath``
*  ``$YOUR_ECLIPSE_WTP_PROJECT/build.xml``

.. tabularcolumns:: |p{0.25\linewidth}|p{0.30\linewidth}|p{0.30\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 25 30 30 5 5 5

    * - Library Name
      - Before
      - After
      - Non
      - JPA
      - MB2
    * - TERASOLUNA Server Framework for Java Common Library
      - terasoluna-gfw-common-1.0.x.RELEASE
      - terasoluna-gfw-common-5.0.0.RELEASE
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-web-1.0.x.RELEASE
      - terasoluna-gfw-web-5.0.0.RELEASE
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-security-core-1.0.x.RELEASE
      - terasoluna-gfw-security-core-5.0.0.RELEASE
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-security-web-1.0.x.RELEASE
      - terasoluna-gfw-security-web-5.0.0.RELEASE
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-jpa-1.0.x.RELEASE
      - terasoluna-gfw-jpa-5.0.0.RELEASE
      -
      - \*
      -
    * -
      - terasoluna-gfw-mybatis2-1.0.x.RELEASE
      - terasoluna-gfw-mybatis2-5.0.0.RELEASE
      -
      -
      - \*
    * - Spring Framework
      - spring-aop-3.2.x.RELEASE
      - spring-aop-4.1.4.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-aspects-3.2.x.RELEASE
      - spring-aspects-4.1.4.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-beans-3.2.x.RELEASE
      - spring-beans-4.1.4.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-context-3.2.x.RELEASE
      - spring-context-4.1.4.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-context-support-3.2.x.RELEASE
      - spring-context-support-4.1.4.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-core-3.2.x.RELEASE
      - spring-core-4.1.4.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-expression-3.2.x.RELEASE
      - spring-expression-4.1.4.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-jdbc-3.2.x.RELEASE
      - spring-jdbc-4.1.4.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-orm-3.2.x.RELEASE
      - spring-orm-4.1.4.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-tx-3.2.x.RELEASE
      - spring-tx-4.1.4.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-web-3.2.x.RELEASE
      - spring-web-4.1.4.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-webmvc-3.2.x.RELEASE
      - spring-webmvc-4.1.4.RELEASE
      - \*
      - \*
      - \*
    * - Spring Data Commons
      - spring-data-commons-1.6.4.RELEASE
      - spring-data-commons-1.9.1.RELEASE
      - \*
      - \*
      - \*
    * - Spring Security
      - spring-security-acl-3.1.4.RELEASE
      - spring-security-acl-3.2.5.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-security-config-3.1.4.RELEASE
      - spring-security-config-3.2.5.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-security-core-3.1.4.RELEASE
      - spring-security-core-3.2.5.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-security-taglibs-3.1.4.RELEASE
      - spring-security-taglibs-3.2.5.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-security-web-3.1.4.RELEASE
      - spring-security-web-3.2.5.RELEASE
      - \*
      - \*
      - \*
    * - Hibernate
      - hibernate-core-4.2.3.Final
      - hibernate-core-4.3.7.Final
      -
      - \*
      -
    * -
      - hibernate-entitymanager-4.2.3.Final
      - hibernate-entitymanager-4.3.7.Final
      -
      - \*
      -
    * - Hibernate Commons Annotations
      - hibernate-commons-annotations-4.0.2.Final
      - hibernate-commons-annotations-4.0.5.Final
      -
      - \*
      -
    * - Javassist
      - javassist-api-3.15.0-GA
      - javassist-api-3.18.1-GA
      -
      - \*
      -
    * - Spring Data JPA
      - spring-data-jpa-1.4.3.RELEASE
      - spring-data-jpa-1.7.1.RELEASE
      -
      - \*
      -
    * - AspectJ
      - aspectjrt-1.7.4
      - aspectjrt-1.8.4
      - \*
      - \*
      - \*
    * -
      - aspectjweaver-1.7.4
      - aspectjweaver-1.8.4
      - \*
      - \*
      - \*
    * - Logback
      - logback-classic-1.0.13
      - logback-classic-1.1.2
      - \*
      - \*
      - \*
    * -
      - logback-core-1.0.13
      - logback-core-1.1.2
      - \*
      - \*
      - \*
    * - SLF4J
      - jcl-over-slf4j-1.7.5
      - jcl-over-slf4j-1.7.8
      - \*
      - \*
      - \*
    * -
      - slf4j-api-1.7.5
      - slf4j-api-1.7.8
      - \*
      - \*
      - \*
    * - Bean Validation API
      - validation-api-1.0.0.GA
      - validation-api-1.1.0.Final
      - \*
      - \*
      - \*
    * - Hibernate Validator
      - hibernate-validator-4.3.1.Final
      - hibernate-validator-5.1.3.Final
      - \*
      - \*
      - \*
    * - JBoss Logging 3
      - jboss-logging-3.1.0.GA
      - jboss-logging-3.1.3.GA
      - \*
      - \*
      - \*
    * - Apache Commons BeanUtils
      - commons-beanutils-1.8.3
      - commons-beanutils-1.9.2
      - \*
      - \*
      - \*
    * - Dozer
      - dozer-5.4.0
      - dozer-5.5.1
      - \*
      - \*
      - \*
    * - Apache Commons Lang
      - commons-lang3-3.1
      - commons-lang3-3.3.2
      - \*
      - \*
      - \*
    * - Joda Time
      - joda-time-2.2
      - joda-time-2.5
      - \*
      - \*
      - \*
    * - Jadira Usertype
      - usertype.core-3.0.0.GA
      - usertype.core-3.2.0.GA
      -
      - \*
      -
    * -
      - usertype.spi-3.0.0.GA
      - usertype.spi-3.2.0.GA
      -
      - \*
      -
    * - Apache Commons DBCP
      - commons-dbcp-1.2.2
        .patch_DBCP264_DBCP372
      - commons-dbcp2-2.0.1
      - \*
      - \*
      - \*
    * - Apache Commons Pool
      - commons-pool-1.6
      - commons-pool2-2.2
      - \*
      - \*
      - \*
    * - Commons Digester
      - commons-digester-2.0
      - commons-digester-2.1
      - \*
      - \*
      - \*
    * - Tiles
      - tiles-api-2.2.2
      - tiles-api-3.0.5
      - \*
      - \*
      - \*
    * -
      - tiles-core-2.2.2
      - tiles-core-3.0.5
      - \*
      - \*
      - \*
    * -
      - tiles-jsp-2.2.2
      - tiles-jsp-3.0.5
      - \*
      - \*
      - \*
    * -
      - tiles-servlet-2.2.2
      - tiles-servlet-3.0.5
      - \*
      - \*
      - \*
    * -
      - tiles-template-2.2.2
      - tiles-template-3.0.5
      - \*
      - \*
      - \*
    * - Guava
      - guava-13.0.1
      - guava-17.0
      - \*
      - \*
      - \*

[Step 6]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
Eclipse WTP projectから以下のlibraryの参照を削除する。

* ``$YOUR_ECLIPSE_WTP_PROJECT/.classpath``

.. tabularcolumns:: |p{0.30\linewidth}|p{0.55\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 30 55 5 5 5

    * - Library Name
      - Prefix jar file
      - Non
      - JPA
      - MB2
    * - Java Persistence API 2.0
      - hibernate-jpa-2.0-api-1.0.1.Final
      -
      - \*
      -
    * - Java Transaction API 1.1
      - jboss-transaction-api_1.1_spec-1.0.1.Final
      -
      - \*
      -
    * - Jackson
      - jackson-core-asl-1.9.7
      - \*
      - \*
      - \*
    * -
      - jackson-mapper-asl-1.9.7
      - \*
      - \*
      - \*

**[全てのblank projectが対象]**

.. code-block:: xml

    <!-- ### Need to delete following classpath entries ### -->

    <!-- omitted -->

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/jackson-core-asl-1.9.7.jar"
        sourcepath="libsrc/jackson-core-asl-1.9.7-sources.jar" />

    <!-- omitted -->

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/jackson-mapper-asl-1.9.7.jar"
        sourcepath="libsrc/jackson-mapper-asl-1.9.7-sources.jar" />

    <!-- omitted -->

**[JPA blank projectが対象]**

.. code-block:: xml

    <!-- ### Need to delete following classpath entries ### -->

    <!-- omitted -->

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/hibernate-jpa-2.0-api-1.0.1.Final.jar"
        sourcepath="libsrc/hibernate-jpa-2.0-api-1.0.1.Final-sources.jar" />

    <!-- omitted -->

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/jboss-transaction-api_1.1_spec-1.0.1.Final.jar"
        sourcepath="libsrc/jboss-transaction-api_1.1_spec-1.0.1.Final-sources.jar" />

    <!-- omitted -->


[Step 7]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
Eclipse WTP projectに以下のlibraryの参照を追加する。

* ``$YOUR_ECLIPSE_WTP_PROJECT/.classpath``

.. tabularcolumns:: |p{0.30\linewidth}|p{0.55\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 30 55 5 5 5

    * - Library Name
      - Prefix jar file
      - Non
      - JPA
      - MB2
    * - Java Persistence API 2.1
      - hibernate-jpa-2.1-api-1.0.0.Final
      -
      - \*
      -
    * - Java Annotation Indexer
      - jandex-1.1.0.Final
      -
      - \*
      -
    * - JBoss Logging I18n Annotations
      - jboss-logging-annotations-1.2.0.Final
      -
      - \*
      -
    * - Java Transaction API 1.2
      - jboss-transaction-api_1.2_spec-1.0.0.Final
      -
      - \*
      -
    * - Jackson
      - jackson-annotations-2.4.4
      - \*
      - \*
      - \*
    * -
      - jackson-core-2.4.4
      - \*
      - \*
      - \*
    * -
      - jackson-databind-2.4.4
      - \*
      - \*
      - \*
    * -
      - jackson-datatype-joda-2.4.4
      - \*
      - \*
      - \*
    * - Dozer
      - dozer-spring-5.5.1
      - \*
      - \*
      - \*
    * - Tiles Autotag Core
      - tiles-autotag-core-runtime-1.1.0
      - \*
      - \*
      - \*
    * - Tiles Request
      - tiles-request-servlet-1.0.6
      - \*
      - \*
      - \*
    * -
      - tiles-request-api-1.0.6
      - \*
      - \*
      - \*
    * -
      - tiles-request-jsp-1.0.6
      - \*
      - \*
      - \*
    * - Spring ORM for ibatis
      - spring-orm-ibatis-4.1.4_ibatis
      -
      -
      - \*


**[全てのblank projectが対象]**

.. code-block:: xml

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/jackson-annotations-2.4.4.jar"
        sourcepath="libsrc/jackson-annotations-2.4.4-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/jackson-core-2.4.4.jar"
        sourcepath="libsrc/jackson-core-2.4.4-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/jackson-databind-2.4.4.jar"
        sourcepath="libsrc/jackson-databind-2.4.4-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/jackson-datatype-joda-2.4.4.jar"
        sourcepath="libsrc/jackson-datatype-joda-2.4.4-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/dozer-spring-5.5.1.jar"
        sourcepath="libsrc/dozer-spring-5.5.1-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/tiles-autotag-core-runtime-1.1.0.jar"
        sourcepath="libsrc/tiles-autotag-core-runtime-1.1.0-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/tiles-request-servlet-1.0.6.jar"
        sourcepath="libsrc/tiles-request-servlet-1.0.6-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/tiles-request-api-1.0.6.jar"
        sourcepath="libsrc/tiles-request-api-1.0.6-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/tiles-request-jsp-1.0.6.jar"
        sourcepath="libsrc/tiles-request-jsp-1.0.6-sources.jar" />


**[JPA blank projectが対象]**

.. code-block:: xml

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/hibernate-jpa-2.1-api-1.0.0.Final.jar"
        sourcepath="libsrc/hibernate-jpa-2.1-api-1.0.0.Final-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/jandex-1.1.0.Final.jar"
        sourcepath="libsrc/jandex-1.1.0.Final-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/jboss-logging-annotations-1.2.0.Final.jar"
        sourcepath="libsrc/jboss-logging-annotations-1.2.0.Final-sources.jar" />

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/jboss-transaction-api_1.2_spec-1.0.0.Final.jar"
        sourcepath="libsrc/jboss-transaction-api_1.2_spec-1.0.0.Final-sources.jar" />


**[MyBatis2 blank projectが対象]**

.. code-block:: xml

    <classpathentry kind="lib"
        path="src/main/webapp/WEB-INF/lib/spring-orm-ibatis-4.1.4_ibatis.jar"
        sourcepath="libsrc/spring-orm-ibatis-4.1.4_ibatis-sources.jar" />
