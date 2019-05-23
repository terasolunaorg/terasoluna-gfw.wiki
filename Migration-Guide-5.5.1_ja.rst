5.4.1から5.5.1への移行ガイド
=====================================

.. only:: html

 .. contents:: 目次
    :depth: 2
    :local:

5.5.1での主な変更点
--------------------

5.5.1での主な変更点は以下の通りです。


* 依存関係の管理をSpring Bootが提供するspring-boot-dependenciesで行うよう変更
* Java SE 7がサポート対象外となり、新規にJava SE 11のサポートを開始
* Spring Frameworkを5.1.4へ更新
* Spring Securityを5.1.3へ更新
* MyBatisを3.5.0へ更新
* Hibernate ORMを5.3.7へ更新
* 共通ライブラリの仕様を一部変更
* ブランクプロジェクトの変更

.. migration_overview_5.5.1_spring_io:
.. migration_overview_5.5.1_java_support
.. migration_overview_5.5.1_spring_fw:
.. migration_overview_5.5.1_spring_security:
.. migration_overview_5.5.1_mybatis:
.. migration_overview_5.5.1_hibernate:
.. migration_overview_5.5.1_gfw_function:
.. migration_overview_5.5.1_blank:



.. _migration_overview_5.5.1_spring_io:

依存関係の管理をSpring Bootが提供するspring-boot-dependenciesで行うよう変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
依存関係の管理をSpring IO Platformから、Spring Bootが提供するspring-boot-dependenciesで行うよう変更しました。
spring-boot-dependenciesは2.1.2.RELEASEを利用します。


.. _migration_overview_5.5.1_java_support:

Java SE 7をサポート対象外とし、新規にJava SE 11のサポートを開始
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Java SE 7をサポート対象外とし、互換性を考慮しなくなりました。
また、新規にJava SE 11のサポートを開始しました。


.. _migration_overview_5.5.1_spring_fw:

Spring Frameworkを5.1.4へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.5.1から、Spring Framework 5.1.4.RELEASEへ更新しました。


.. _migration_overview_5.5.1_spring_security:

Spring Securityを5.1.3へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.5.1から、Spring Security 5.1.3.RELEASEへ更新しました。


.. _migration_overview_5.5.1_mybatis:

MyBatisを3.5.0へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.5.1から、MyBatis 3.5.0へ更新しました。この更新にあわせて、MyBatis Springを2.0.0へ更新しました。


.. _migration_overview_5.5.1_hibernate:

Hibernate ORMを5.3.7へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.5.1から、Hibernate ORM 5.3.7.Finalへ更新しました。


.. _migration_overview_5.5.1_gfw_function:

共通ライブラリの仕様を一部変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.5.1から、共通ライブラリの一部仕様を変更しました。

* [\ `#858 <https://github.com/terasolunaorg/terasoluna-gfw/issues/858>`_\ ] Apply Spring Boot Dependencies 2.1

*

*

*

.. _migration_overview_5.5.1_blank:

ブランクプロジェクトの変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.5.1から、ブランクプロジェクトの一部設定ファイルを変更しました。

* [\ `single#370 <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/issues/370>`_\ ]
  [\ `multi#424 <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/424>`_\ ] Change password encoder for bcrypt to pbkdf2

*

*

5.4.1から5.5.1への移行手順
--------------------------------------------------------------------------------

移行手順は、以下の通りです。

 .. note:: **凡例**

    | **Required** : 手順の適用は必須
    | **Required by case** : 手順の適用は条件付きで必須
    | **Optional** : 手順の適用を推奨 (必要に応じて手順の適用を実施)
    | **-** : 手順の適用は必要なし

**[全般]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - ステップ
      - 手順
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - 1.
      - 依存ライブラリを更新
      - **Required**
      - **Required**
      - **Required**

**[共通ライブラリ]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - ステップ
      - 手順
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - 2.
      - 
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - .
      - TraceLoggingInterceptorでwarnHandlingNanosを設定する方法の修正
      - **Required by case**
      - **Required by case**
      - **Required by case**


**[Blank project]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - ステップ
      - 手順
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - .
      - PasswordEncoderの定義の変更
      - **Optional**
      - **Optional**
      - **Optional**

**[Spring Framework]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - ステップ
      - 手順
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - .
      - Spring Framework 5よりJasperReportsがサポートされなくなったことに伴う対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - .
      - Spring Framework 5よりSpELにnull-safetyの機能が追加されたことに伴う対応
      - **Required by case**
      - **Required by case**
      - **Required by case**
    * - X.
      - アップロードファイルのサイズ超過時に発生する例外が詳細化されたことに伴う修正
      - **Optional**
      - **Optional**
      - **Optional**

**[Spring Security]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - ステップ
      - 手順
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - .
      - 非推奨のPasswordEncoderが廃止されたことに伴う修正
      - **Required by case**
      - **Required by case**
      - **Required by case**

**[Hibernate ORM]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.30\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|p{0.20\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 45 15 15 15

    * - ステップ
      - 手順
      - MavenMultiple Projects
      - MavenSingle Project
      - EclipseWTP Project
    * - .
      - Hibernate 5.2.12より関連Entityのロードタイミングが改善されたことへの対応
      - **Required by case**
      - **Required by case**
      - **Required by case**


[Step 1] 依存ライブラリを更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
TERASOLUNA Server Framework for Java (5.x)の共通ライブラリと依存ライブラリを更新してください。
以下に、この手順により更新される代表的な依存ライブラリを示します。

.. tabularcolumns:: |p{0.35\linewidth}|p{0.25\linewidth}|p{0.25\linewidth}|p{0.15\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 35 25 25 15

    * - ライブラリ名
      - 更新前バージョン
      - 更新後バージョン
      - 備考
    * - TERASOLUNA Server Framework for Java (5.x) Common Library
      - 5.4.1.RELEASE
      - **5.5.1.RELEASE**
      -
    * - Spring Framework
      - 4.3.14.RELEASE
      - **5.1.4.RELEASE**
      -
    * - Spring Data
      - 1.13.7.RELEASE
      - **2.1.4.RELEASE**
      -
    * - Spring Security
      - 4.2.4.RELEASE
      - **5.1.3.RELEASE**
      -
    * - Spring Security OAuth2
      - 2.0.14.RELEASE
      - **2.2.4.RELEASE**
      -
    * - MyBatis3
      - 3.4.5
      - **3.5.0**
      -
    * - MyBatis Spring
      - 1.3.1
      - **2.0.0**
      -
    * - Hibernate ORM
      - 5.0.12.Final
      - **5.3.7.Final**
      -
    * - Hibernate Validator
      - 5.3.5.Final
      - **6.0.14.Final**
      -
    * - Jackson
      - 2.8.10
      - **2.9.8**
      -
    * - Dozer
      - 5.5.1
      - **6.4.1**
      -
    * - Joda Time
      - 2.9.9
      - **2.10.1**
      -
    * - OpenPDF
      - \-
      - **1.0.5**
      - Added
    * - Apache POI
      - 3.15
      - **3.17**
      -
    * - Apache HttpClient
      - 4.5.3
      - **4.5.6**
      -
    * - Guava
      - 20
      - **27.0.1-jre**
      -
    * - Lombok
      - 1.16.18
      - **1.18.4**
      -

**[手順が必要なケース]**

この手順の適用は必須です。


[Step 1-1] Maven Multiple Projectsを利用している場合
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

この更新手順は、`mvn archetype <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank>`__
を使用して作成したプロジェクト向けです。

親プロジェクトのpomファイルの ``version`` を ``5.5.1.RELEASE`` に修正してください。

* (``$YOUR_MULTIPLE_PROJECT_ROOT/pom.xml``)

.. code-block:: xml

    <!-- omitted -->
    <parent>
        <groupId>org.terasoluna.gfw</groupId>
        <artifactId>terasoluna-gfw-parent</artifactId>
        <version>5.5.1.RELEASE</version>                    <!-- ### 修正箇所 ### -->
    </parent>
    <!-- omitted -->


[Step 1-2] Maven Single Projectを利用している場合
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

この更新手順は、`mvn archetype <https://github.com/terasolunaorg/terasoluna-gfw-web-blank>`__
を使用して作成したプロジェクト、又は `release site <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/>`_
からダウンロードしたプロジェクト向けです。

プロジェクトのpomファイルの ``version`` を ``5.5.1.RELEASE`` にしてください。

*  (``$YOUR_SINGLE_PROJECT/pom.xml``)

.. code-block:: xml

    <!-- omitted -->
    <parent>
        <groupId>org.terasoluna.gfw</groupId>
        <artifactId>terasoluna-gfw-parent</artifactId>
        <version>5.5.1.RELEASE</version>                    <!-- ### 修正箇所 ### -->
    </parent>
    <!-- omitted -->


[Step 2] 
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

[Step X] TraceLoggingInterceptorでwarnHandlingNanosを設定する方法の修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

\ `TraceLoggingInterceptorでwarnHandlingNanosを設定する <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/GeneralFuncDetail/Logging.html#tracelogginginterceptor>`_\ 実装例が修正されました。

以前の実装例では\ ``TraceLoggingInterceptor``\の\ ``warnHandlingNanos``\プロパティに数式\ ``#{10 * 1000 * 1000 * 1000}``\を指定し、Controllerの処理時間が10000000000ナノ秒（10秒）を超えるとWARNログが出力することを期待していました。
実際には10000000000はintの最大値2147483647を超えるためオーバーフローによって1410065412が指定され、Controllerの処理時間が1410065412ナノ秒（約1.4秒）を超えるとWARNログが出力されてしまう形となります。

**[手順が必要なケース]**

以下のケースと一致する場合は、次の修正を行ってください。

* \ ``TraceLoggingInterceptor``\の\ ``warnHandlingNanos``\プロパティに、int型の数式かint型の数式を値として持つプロパティを指定している場合。

**[修正方法]**

\ ``warnHandlingNanos``\の設定を以下のいずれかのように変更してください。

【修正前】

.. code-block:: xml

    <mvc:interceptors>
        <!-- omitted -->
        <mvc:interceptor>
            <mvc:mapping path="/**" />
            <mvc:exclude-mapping path="/resources/**" />
            <bean
                class="org.terasoluna.gfw.web.logging.TraceLoggingInterceptor">
                <property name="warnHandlingNanos" value="#{10 * 1000 * 1000 * 1000}" />
            </bean>
        </mvc:interceptor>
        <!-- omitted -->
    </mvc:interceptors>

【修正後】

* long型の数式を指定する

.. code-block:: xml

    <mvc:interceptors>
        <!-- omitted -->
        <mvc:interceptor>
            <mvc:mapping path="/**" />
            <mvc:exclude-mapping path="/resources/**" />
            <bean
                class="org.terasoluna.gfw.web.logging.TraceLoggingInterceptor">
                <property name="warnHandlingNanos" value="#{10L * 1000L * 1000L * 1000L}" />
            </bean>
        </mvc:interceptor>
        <!-- omitted -->
    </mvc:interceptors>

* 固定値で指定する

.. code-block:: xml

    <mvc:interceptors>
        <!-- omitted -->
        <mvc:interceptor>
            <mvc:mapping path="/**" />
            <mvc:exclude-mapping path="/resources/**" />
            <bean
                class="org.terasoluna.gfw.web.logging.TraceLoggingInterceptor">
                <property name="warnHandlingNanos" value="10000000000" />
            </bean>
        </mvc:interceptor>
        <!-- omitted -->
    </mvc:interceptors>


[Step X] PasswordEncoderの定義の変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

TERASOLUNA Server Framework for Javaでは5.5.1から、OWASP(Open Web Application Security Project)で推奨されるPBKDF2アルゴリズムの使用を推奨しています。

ブランクプロジェクトの5.5.1からは、\ ``PasswordEncoder``\をPBKDF2アルゴリズムを使用する形に変更しました。

現在利用している\ ``PasswordEncoder``\から、\ ``Pbkdf2PasswordEncoder``\に移行することを推奨します。

**[手順が必要なケース]**

この手順の適用は任意です。必要に応じて、次の修正を行ってください。

**[修正方法]**

\ ``BCryptPasswordEncoder``\を\ ``Pbkdf2PasswordEncoder``\に移行する場合、以下のように書き換える。

【修正前】

.. code-block:: xml

    <bean id="passwordEncoder" class="org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder" /> 

【修正後】

.. code-block:: xml

    <bean id="passwordEncoder" class="org.springframework.security.crypto.password.DelegatingPasswordEncoder">
        <constructor-arg name="idForEncode" value="pbkdf2" />
        <constructor-arg name="idToPasswordEncoder">
            <map>
                <entry key="pbkdf2">
                    <bean class="org.springframework.security.crypto.password.Pbkdf2PasswordEncoder" />
                </entry>
            </map>
        </constructor-arg>
        <property name="defaultPasswordEncoderForMatches">
            <bean class="org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder" />
        </property>
    </bean>

\ ``PasswordEncoder``\の変更によってハッシュ値が移行前より長くなるため、データベースでは適宜カラムサイズを変更する必要がある。

詳細については、開発ガイドラインの\ `DelegatingPasswordEncoder <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/Security/Authentication.html#delegatingpasswordencoder>`_\を参照してください。


[Step X] 非推奨アルゴリズムのPasswordEncoderが廃止されたことに伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**[手順が必要なケース]**

Spring Security 5.0 で廃止になった非推奨アルゴリズムの\ ``PasswordEncoder``\（\ ``ShaPasswordEncoder``\等）を利用している場合。

**[修正方法]**

廃止になった非推奨アルゴリズムの\ ``PasswordEncoder``\の代替として、\ ``MessageDigestPasswordEncoder``\を使用する。
\ ``MessageDigestPasswordEncoder``\はソルトがランダムに決まる仕様であるため、ソルトを指定することはできない。

5.4.1版開発ガイドラインの\ `ShaPasswordEncoderの利用 <http://terasolunaorg.github.io/guideline/5.4.1.RELEASE/ja/Security/Authentication.html#shapasswordencoder>`_\の実装から移行する場合、以下のように書き換える。

\ ``MessageDigestPasswordEncoder``\を\ ``applicationContext.xml``\にBean定義する。

【修正前】

.. code-block:: xml

    <bean id ="passwordEncoder"
        class="org.springframework.security.authentication.encoding.ShaPasswordEncoder">
        <constructor-arg value="512" />
        <property name="iterations" value="1000" />
    </bean>


【修正後】

.. code-block:: xml

    <bean id="passwordEncoder"
        class="org.springframework.security.crypto.password.MessageDigestPasswordEncoder">
        <constructor-arg name="algorithm" value="SHA-512" />
        <property name="iterations" value="1000" />
    <bean>

|

spring-security.xmlの定義を以下のように修正する。

【修正前】

.. code-block:: xml

    <bean id="authenticationProvider"
        class="org.springframework.security.authentication.dao.DaoAuthenticationProvider">
        <!-- omitted -->
        <property name="saltSource" ref="saltSource" />
        <property name="userDetailsService" ref="userDetailsService" />
        <property name="passwordEncoder" ref="passwordEncoder" />
    </bean>

    <bean id="saltSource"
        class="org.springframework.security.authentication.dao.ReflectionSaltSource">
        <property name="userPropertyToUse" value="username" />
    </bean>


【修正後】

.. code-block:: xml

    <bean id="authenticationProvider"
        class="org.springframework.security.authentication.dao.DaoAuthenticationProvider">
        <!-- omitted -->
        <property name="userDetailsService" ref="userDetailsService" />
        <property name="passwordEncoder" ref="passwordEncoder" />
    </bean>

|

既に固定のソルトでハッシュ化されたパスワードに対応するため、\ ``UserDetails``\のコンストラクタに以下の処理を追加する。

パスワードにソルトが付与されていない（文字列の先頭が\ ``{``\でない）場合、ソルトをパスワードの先頭に付与する。

* UserDetailsの実装クラスへの処理の追加例

.. code-block:: java

    public class AccountUserDetails implements UserDetails {

        private final Account account;
        private final Collection<GrantedAuthority> authorities;

        public AccountUserDetails(
            Account account, Collection<GrantedAuthority> authorities) {
            this.account = account;
            // 追加箇所 開始
            if(!account.getPassword.startsWith("{")){
                account.setPassword("{" + account.getUsername + "}" + account.getPassword);
            }
            // 追加箇所 終了
            this.authorities = authorities;
        }

        // ommited

    }

|

\ ``MessageDigestPasswordEncoder``\はハッシュ化したパスワードにソルトを付与するため、ハッシュ値が移行前より長くなる。
データベースでは適宜カラムサイズを変更する必要がある。

詳細については、開発ガイドラインの\ `MessageDigestPasswordEncoderの利用 <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/Security/Authentication.html#messagedigestpasswordencoder>`_\を参照してください。


[Step X] Spring Framework 5よりJasperReportsがサポートされなくなったことに伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Framework 5よりJasperReportsがサポートされなくなりました。

以下のパッケージのクラス（Spring FrameworkとJasperReportsの連携クラス）が削除されたため、これらを利用しているプロジェクトがコンパイルエラーとなります。

* `org.springframework.ui.jasperreports`
* `org.springframework.web.servlet.view.jasperreports`

JasperReportsを継続して使用するためには、上記に相当するクラスを独自に実装する必要があります。

**[手順が必要なケース]**

\ ``JasperReportsCsvView``\等のSpring FrameworkとJasperReportsとの連携クラスを使用している場合。

**[修正方法]**

JasperReportsを継続して使用するためには、上記に相当するクラスを独自に実装する必要があります。

なお推奨はいたしませんが、\ `Spring Framework 4.3.14.RELEASE <https://github.com/spring-projects/spring-framework/tree/v4.3.14.RELEASE>`_\で提供される
上記のパッケージのソースコードをコピーしてプロジェクト上に配置することで、今まで通りJasperReportsを利用できることを確認しています。
（検証ではCSVファイルのダウンロードができることを確認しています。）

移行に際しては、プロジェクトチームの責任の下、十分な回帰試験を実施するようお願いいたします。
また、Spring Frameworkのソースコードを流用される場合は、ソフトウェアライセンスに基づき適切な対応を行ってください。


[Step X] Spring Framework 5よりSpELにnull-safetyの機能が追加されたことに伴う対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Framework 5より、SpringのコアAPIに\ `null-safety <https://docs.spring.io/spring/docs/5.1.4.RELEASE/spring-framework-reference/core.html#null-safety>`_\ の機能が取り入れられ、
SpELが解釈される際の\ ``null``\に対する動作も変更(\ `SPR-15540 <https://jira.spring.io/browse/SPR-15540>`_\ )されました。

これにより、SpELが解釈した値が\ ``null``\ となった場合、従来とは異なる動きをする場合があります。

例えば、\ ``Map``\ から値を取得するSpELでキー値に\ ``null``\ となる値を入力すると、
Spring Framework 4以前ではそのまま\ ``Map``\ に\ ``null``\ が渡され該当する値がないため\ ``null``\ が返却されていましたが、
Spring Framework 5以降ではキーとなるSpELを評価した結果に対する\ ``null``\ チェックが追加されており、\ ``null``\ の場合は\ ``IllegalStateException``\ が発生するようになりました。

**[手順が必要なケース]**

SpELを利用し、かつ、\ ``null``\ を考慮した実装を行っていない場合

**[修正方法]**

\ ``Map``\ を利用するSpELではキーとする値に対して事前に\ ``null``\ チェックを行うなど、\ ``null``\ を考慮した実装になるように修正を行ってください。

例えば以下のような実装を行っていた場合、\ ``departmentCode``\ が\ ``null``\ でないことをチェックするように修正してください。

【修正前】

.. code-block:: java

    @PreAuthorize("#employee.department[#account.departmentCode] == '人事部'")
    public User getUserInformation(Employee employee, Account account) {
        // omitted
    }

【修正後】

.. code-block:: java

    @PreAuthorize("#account.departmentCode != null && #employee.department[#account.departmentCode] == '人事部'")
    public User getUserInformation(Employee employee, Account account) {
        // omitted
    }


[Step X] アップロードファイルのサイズ超過時に発生する例外が詳細化されたことに伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Spring 5.0より、アップロードされたファイルやマルチパートのリクエストが指定サイズを超過した場合に、\ ``MultipartException``\のサブクラスの\ ``MaxUploadSizeExceededException``\をスローするように改善されました。

ただし、本改善ではAPサーバがスローしたサイズ超過等の例外のメッセージに応じて\ ``MultipartException``\とするか\ ``MaxUploadSizeExceededException``\を決定しており、APサーバの実装によっては超過であっても
従来通り\ ``MultipartException``\をスローします。
Tomcat 9.0.10およびWebLogic 12.2.1.3において、\ ``MaxUploadSizeExceededException``\となることを確認しています。

\ ``MultipartException``\については、開発ガイドラインの\ `ファイルアップロードの例外ハンドリング設定 <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/WebApplicationDetail/FileUpload.html#id5>`_\を参照してください。

**[手順が必要なケース]**

この手順の適用は任意です。以下のすべてと一致する場合は、次の実装を行ってください。

* 使用するAPサーバで、アップロードされたファイルやマルチパートのリクエストが指定サイズを超過した例外が\ ``MaxUploadSizeExceededException``\に解釈される。
* 業務仕様上、アップロードされたファイルやマルチパートのリクエストのサイズ超過とその他の例外を区別する必要がある。

なお、利用するAPサーバで\ ``MaxUploadSizeExceededException``\に解釈されるかどうかは、動作検証していただくか各ベンダーにお問い合わせください。

**[備考]**

サイズ超過とその他の例外を区別する必要がない場合でも、発生する例外が\ ``MultipartException``\から\ ``MaxUploadSizeExceededException``\になることによる影響がないか確認をおこなってください。

**[実装方法]**

\ ``MultipartException``\の例外ハンドリングを行っている箇所で、同様に\ ``MaxUploadSizeExceededException``\をハンドリングするよう変更してください。

* \ ``MiltipartFilter``\使用時の実装例

\ ``error-page``\要素は上から順に評価されるため、\ ``MaxUploadSizeExceededException``\は\ ``MultipartException``\の前に追加してください。

.. code-block:: xml

    <!-- ### 追加箇所 開始 ### -->
    <error-page>
        <exception-type>org.springframework.web.multipart.MaxUploadSizeExceededException</exception-type>
        <location>/WEB-INF/views/common/error/fileUploadSizeOverError.jsp</location>
    </error-page>
    <!-- ### 追加箇所 終了 ### -->

    <error-page>
        <exception-type>org.springframework.web.multipart.MultipartException</exception-type>
        <location>/WEB-INF/views/common/error/fileUploadError.jsp</location>
    </error-page>


* \ ``MiltipartFilter``\を使用しない場合の実装例

\ ``SimpleMappingExceptionResolver``\の\ ``exceptionMappings``\プロパティに指定した例外は上から順に評価されるため、\ ``MaxUploadSizeExceededException``\は\ ``MultipartException``\の前に追加してください。

.. code-block:: xml

    <bean class="org.terasoluna.gfw.web.exception.SystemExceptionResolver">
        <!-- omitted -->
        <property name="exceptionMappings">
            <map>
                <!-- omitted -->
                <entry key="MaxUploadSizeExceededException"
                       value="common/error/fileUploadSizeOverError" />  <!-- ### 追加箇所 ### -->
                <entry key="MultipartException"
                       value="common/error/fileUploadError" />
            </map>
        </property>
        <property name="statusCodes">
            <map>
                <!-- omitted -->
                <entry key="common/error/fileUploadSizeOverError" value="400" />  <!-- ### 追加箇所 ### -->
                <entry key="common/error/fileUploadError" value="400" />
            </map>
        </property>
        <!-- omitted -->
    </bean>


[Step X] Hibernate 5.2.12より関連Entityのロードタイミングが改善されたことへの対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Hibernate 5.2.12より関連EntityのLazy Loadにおけるロードタイミングが改善されました。
この変更により、キー項目（\ ``@Id``\項目）にアクセスしたときは関連Entityがロードされず、キー項目以外にアクセスしたときのみロードされるようになりました。

キー項目にアクセスすることで関連Entityのロードを行っている場合に、この変更の影響を受ける可能性があります。
キー項目にアクセスしてもロードが行われないため、意図しないポイントで関連Entityのロードが行われることになります。
EntityManagerの生存期間外で関連Entityのロードが行われた場合、\ ``org.hibernate.LazyInitializationException``\が発生しますので、ご注意ください。

**[手順が必要なケース]**

以下の条件をすべて満たす場合

* データベースアクセスにJPAを利用している
* 関連EntityのLazy Loadを利用している
* キー項目（\ ``@Id``\項目）にアクセスすることで関連Entityのロードを行っている

なお、関連エンティティのLazy Loadを利用しているかどうかの判断は開発ガイドラインの `IDを指定してEntityを1件取得 <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/DataAccessDetail/DataAccessJpa.html#identity1>`_ のNote「関連Entityのロードタイミングについて」をご参照ください。

また、キー項目（\ ``@Id``\項目）にアクセスすることで関連Entityのロードを行っている実装例を以下に記載します。

以下の例では、Serviceクラスから主Entity（\ ``Reserve``\）を通して、関連Entity（\ ``Customer``\）の\ ``customerCode``\にアクセスしています。

主Entity

.. code-block:: java

    @Entity
    @Table(name = "reserve")
    public class Reserve implements Serializable {
        
        // omitted getter and setter
        @JoinColumn(name = "customer_code", referencedColumnName = "customer_code")
        @ManyToOne(optional = false, fetch = FetchType.LAZY)
        private Customer customer;
    }

関連Entity

.. code-block:: java

    @Entity
    @Table(name = "customer")
    public class Customer implements Serializable {
        
        // omitted getter and setter
        @Id
        @Column(name = "customer_code")
        private String customerCode;
        
        @Column(name = "customer_name")
        private String customerName;
    }

Service

.. code-block:: java

    // キー項目にアクセスしている例
    reserve.getCustomer().getCustomerCode();


**[修正方法]**

関連Entityのロードを行っている箇所では、キー項目以外にアクセスするように修正します。
例えば上記例では、\ ``customerCode``\ではなく\ ``customerName``\にアクセスするよう修正します。

**[備考]**

なお、Lazy Loadを行う関連Entityの引き継ぎについては、開発ガイドラインの `OpenEntityManagerInViewInterceptorの設定 <http://terasolunaorg.github.io/guideline/5.5.1.RELEASE/ja/ArchitectureInDetail/DataAccessDetail/DataAccessJpa.html#openentitymanagerinviewinterceptor>`_ のWarning「意図せぬLazyInitializationExceptionの発生を防止するために」も併せてご参照ください。


