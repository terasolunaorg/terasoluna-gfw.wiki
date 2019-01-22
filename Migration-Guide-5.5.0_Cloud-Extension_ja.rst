5.4.1から5.5.0への移行ガイド
=====================================

.. only:: html

 .. contents:: 目次
    :depth: 2
    :local:

5.5.0での主な変更点
--------------------

5.5.0での主な変更点は以下の通りです。


* Spring Frameworkを5.0.8へ更新
* Spring Securityを5.0.7へ更新
* Spring IO PlatformをCairo-SR3へ更新
* MyBatisを3.4.6へ更新
* Hibernate ORMを5.2.17へ更新
* 共通ライブラリの仕様を一部変更
* ブランクプロジェクトの変更

.. migration_overview_5.5.0_spring_io:
.. migration_overview_5.5.0_spring_fw:
.. migration_overview_5.5.0_spring_security:
.. migration_overview_5.5.0_mybatis:
.. migration_overview_5.5.0_hibernate:
.. migration_overview_5.5.0_gfw_function:
.. migration_overview_5.5.0_blank:



.. _migration_overview_5.5.0_spring_io:

Spring IO PlatformをCairo-SR3へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.5.0から、Spring IO PlatformをCairo-SR3へ更新しました。


.. _migration_overview_5.5.0_spring_fw:

Spring Frameworkを5.0.8へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.5.0から、Spring Framework 5.0.8.RELEASEへ更新しました。


.. _migration_overview_5.5.0_spring_security:

Spring Securityを5.0.7へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.5.0から、Spring Security 5.0.7.RELEASEへ更新しました。


.. _migration_overview_5.5.0_mybatis:

MyBatisを3.4.6へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.5.0から、MyBatis 3.4.6へ更新しました。


.. _migration_overview_5.5.0_hibernate:

Hibernate ORMを5.2.17へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.5.0から、Hibernate ORM 5.2.17.Finalへ更新しました。


.. _migration_overview_5.5.0_gfw_function:

共通ライブラリの仕様を一部変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.5.0から、共通ライブラリの一部仕様を変更しました。

* [\ `#830 <https://github.com/terasolunaorg/terasoluna-gfw/issues/830>`_\ ] Upgrade to Spring IO Platform Cairo-SR3

*

*

*

.. _migration_overview_5.5.0_blank:

ブランクプロジェクトの変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.5.0から、ブランクプロジェクトの一部設定ファイルを変更しました。

* [\ `single#370 <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/issues/370>`_\ ]
  [\ `multi#424 <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank/issues/424>`_\ ] Change password encoder for bcrypt to pbkdf2

*

*

5.4.1から5.5.0への移行手順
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
      - 
      - **Required by case**
      - **Required by case**
      - **Required by case**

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


[Step 1] 依存ライブラリを更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
TERASOLUNA Server Framework for Java (5.x)の共通ライブラリと依存ライブラリを更新してください。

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
      - **5.5.0.RELEASE**
      -
    * - Spring Framework
      - 4.3.14.RELEASE
      - **5.0.8.RELEASE**
      -
    * - Spring Data Commons
      - 1.13.7.RELEASE
      - **2.0.9.RELEASE**
      -
    * - Spring Security
      - 4.2.4.RELEASE
      - **5.0.7.RELEASE**
      -
    * - MyBatis3
      - 3.4.5
      - **3.4.6**
      -
    * - Hibernate ORM
      - 5.0.12.Final
      - **5.2.17.Final**
      -
    * - Javassist
      - 3.21.0-GA
      - **3.22.0-GA**
      -
    * - Spring Data JPA
      - 1.11.7.RELEASE
      - **2.0.9.RELEASE**
      -
    * - AspectJ
      - 1.8.10
      - **1.8.13**
      -
    * - Logback
      - 1.1.11
      - **1.2.3**
      -
    * - Jackson
      - 2.8.10
      - **2.9.6**
      -
    * - Jackson Annotations
      - 2.8.0
      - **2.9.0**
      -
    * - Hibernate Validator
      - 5.3.5.Final
      - **6.0.11.Final**
      -
    * - Jboss Logging
      - 3.3.1.Final
      - **3.3.2.Final**
      -
    * - Apache Commons Lang
      - 3.5
      - **3.7**
      -
    * - Dozer
      - 5.5.1
      - **6.4.1**
      -


**[手順が必要なケース]**

この手順の適用は必須です。


[Step 1-1] Maven Multiple Projectsを利用している場合
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

この更新手順は、`mvn archetype <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank>`__
を使用して作成したプロジェクト向けです。

親プロジェクトのpomファイルの ``version`` を ``5.5.0.RELEASE`` に修正してください。

* (``$YOUR_MULTIPLE_PROJECT_ROOT/pom.xml``)

.. code-block:: xml

    <!-- omitted -->
    <parent>
        <groupId>org.terasoluna.gfw</groupId>
        <artifactId>terasoluna-gfw-parent</artifactId>
        <version>5.5.0.RELEASE</version>                    <!-- ### 修正箇所 ### -->
    </parent>
    <!-- omitted -->


[Step 1-2] Maven Single Projectを利用している場合
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

この更新手順は、`mvn archetype <https://github.com/terasolunaorg/terasoluna-gfw-web-blank>`__
を使用して作成したプロジェクト、又は `release site <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/>`_
からダウンロードしたプロジェクト向けです。

プロジェクトのpomファイルの ``version`` を ``5.5.0.RELEASE`` にしてください。

*  (``$YOUR_SINGLE_PROJECT/pom.xml``)

.. code-block:: xml

    <!-- omitted -->
    <parent>
        <groupId>org.terasoluna.gfw</groupId>
        <artifactId>terasoluna-gfw-parent</artifactId>
        <version>5.5.0.RELEASE</version>                    <!-- ### 修正箇所 ### -->
    </parent>
    <!-- omitted -->


[Step 1-3] Eclipse WTP Projectを利用している場合
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

この更新手順は、`release site <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/>`_
からダウンロードしたEclipse WTPプロジェクト向けです。

更新手順は、`Eclipse WTP Project使用時のライブラリ更新 <#eclipse-wtp-project使用時のライブラリ更新>`_ を参照してください。


[Step 2] 
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

[Step X] PasswordEncoderの定義の変更
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

TERASOLUNA Server Framework for Javaでは5.5.0から、OWASP(Open Web Application Security Project)で推奨されるPBKDF2アルゴリズムの使用を推奨しています。

ブランクプロジェクトの5.5.0からは、\ ``PasswordEncoder``\をPBKDF2アルゴリズムを使用する形に変更しました。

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

詳細については、開発ガイドラインの\ `DelegatingPasswordEncoder <http://terasolunaorg.github.io/guideline/5.5.0.RELEASE/ja/Security/Authentication.html#delegatingpasswordencoder>`_\を参照してください。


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

詳細については、開発ガイドラインの\ `MessageDigestPasswordEncoderの利用 <http://terasolunaorg.github.io/guideline/5.5.0.RELEASE/ja/Security/Authentication.html#messagedigestpasswordencoder>`_\を参照してください。

5.5.0用のAppendix
--------------------------------------------------------------------------------

.. _Eclipse_WTP_Project:

Eclipse WTP Project使用時のライブラリ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

この更新手順は、`release site <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/>`_
からダウンロードしたEclipse WTPプロジェクト向けです。

 .. note:: **凡例**

    | **[テーブルヘッダ]**

    | **Non** : O/R Mapperに非依存のブランクプロジェクト
    | **MB3** : MyBatis3用のブランクプロジェクト
    | **JPA** : JPA用のブランクプロジェクト

    | **[備考欄]**

    | \* : オペレーション対象

[Step 1]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
`Eclipse WTP Project of 5.5.0.RELEASE <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/tag/5.5.0.RELEASE>`_ をダウンロードしてください。

[Step 2]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
Eclipseが起動している場合、Eclipseを終了します。

[Step 3]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
``$YOUR_ECLIPSE_WTP_PROJECT/src/main/webapp/WEB-INF/lib`` のjarファイルを更新(削除して追加)してください。

.. tabularcolumns:: |p{0.25\linewidth}|p{0.30\linewidth}|p{0.30\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 25 30 30 5 5 5

    * - ライブラリ名
      - 削除ファイル
      - 追加ファイル
      - Non
      - MB3
      - JPA
    * - TERASOLUNA Server Framework for Java (5.x) Common Library
      - terasoluna-gfw-common-5.4.1.RELEASE.jar
      - terasoluna-gfw-common-5.5.0.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-jodatime-5.4.1.RELEASE.jar
      - terasoluna-gfw-jodatime-5.5.0.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-security-web-5.4.1.RELEASE.jar
      - terasoluna-gfw-security-web-5.5.0.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-5.4.1.RELEASE.jar
      - terasoluna-gfw-web-5.5.0.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-jsp-5.4.1.RELEASE.jar
      - terasoluna-gfw-web-jsp-5.5.0.RELEASE.jar
      - \*
      - \*
      - \*
    * - Spring Framework
      - spring-aop-4.3.14.RELEASE.jar
      - spring-aop-5.0.8.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-aspects-4.3.14.RELEASE.jar
      - spring-aspects-5.0.8.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-beans-4.3.14.RELEASE.jar
      - spring-beans-5.0.8.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-context-4.3.14.RELEASE.jar
      - spring-context-5.0.8.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-context-support-4.3.14.RELEASE.jar
      - spring-context-support-5.0.8.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-core-4.3.14.RELEASE.jar
      - spring-core-5.0.8.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-expression-4.3.14.RELEASE.jar
      - spring-expression-5.0.8.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-jdbc-4.3.14.RELEASE.jar
      - spring-jdbc-5.0.8.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-orm-4.3.14.RELEASE.jar
      - spring-orm-5.0.8.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-tx-4.3.14.RELEASE.jar
      - spring-tx-5.0.8.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-web-4.3.14.RELEASE.jar
      - spring-web-5.0.8.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-webmvc-4.3.14.RELEASE.jar
      - spring-webmvc-5.0.8.RELEASE.jar
      - \*
      - \*
      - \*
    * - Spring Data Commons
      - spring-data-commons-1.13.7.RELEASE.jar
      - spring-data-commons-2.0.9.RELEASE.jar
      - \*
      - \*
      - \*
    * - Spring Security
      - spring-security-acl-4.2.4.RELEASE.jar
      - spring-security-acl-5.0.7.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-config-4.2.4.RELEASE.jar
      - spring-security-config-5.0.7.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-core-4.2.4.RELEASE.jar
      - spring-security-core-5.0.7.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-taglibs-4.2.4.RELEASE.jar
      - spring-security-taglibs-5.0.7.RELEASE.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-web-4.2.4.RELEASE.jar
      - spring-security-web-5.0.7.RELEASE.jar
      - \*
      - \*
      - \*
    * - MyBatis3
      - mybatis-3.4.5.jar
      - mybatis-3.4.6.jar
      - \*
      - \*
      - \*
    * - Hibernate
      - hibernate-core-5.0.12.Final.jar
      - hibernate-core-5.2.17.Final.jar
      - \
      - \
      - \*
    * - 
      - hibernate-entitymanager-5.0.12.Final.jar
      - hibernate-entitymanager-5.2.17.Final.jar
      - \
      - \
      - \*
    * - 
      - javassist-3.21.0-GA.jar
      - javassist-3.22.0-GA.jar
      - \
      - \
      - \*
    * - Spring Data JPA
      - spring-data-jpa-1.11.7.RELEASE.jar
      - spring-data-jpa-2.0.9.RELEASE.jar
      - \
      - \
      - \*
    * - AspectJ
      - aspectjrt-1.8.10.jar
      - aspectjrt-1.8.13.jar
      - \*
      - \*
      - \*
    * - 
      - aspectjweaver-1.8.10.jar
      - aspectjweaver-1.8.13.jar
      - \*
      - \*
      - \*
    * - Logback
      - logback-classic-1.1.11.jar
      - logback-classic-1.2.3.jar
      - \*
      - \*
      - \*
    * - 
      - logback-core-1.1.11.jar
      - logback-core-1.2.3.jar
      - \*
      - \*
      - \*
    * - Jackson
      - jackson-annotations-2.8.0.jar
      - jackson-annotations-2.9.0.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-core-2.8.10.jar
      - jackson-core-2.9.6.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-databind-2.8.10.jar
      - jackson-databind-2.9.6.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-joda-2.8.10.jar
      - jackson-datatype-joda-2.9.6.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-jsr310-2.8.10.jar
      - jackson-datatype-jsr310-2.9.6.jar
      - \*
      - \*
      - \*
    * - Hibernate Validator
      - hibernate-validator-5.3.5.Final.jar
      - hibernate-validator-5.4.2.Final.jar
      - \*
      - \*
      - \*
    * - Jboss Logging
      - jboss-logging-3.3.1.Final.jar
      - jboss-logging-3.3.2.Final.jar
      - \*
      - \*
      - \*
    * - Apache Commons Lang
      - commons-lang3-3.5.jar
      - commons-lang3-3.7.jar
      - \*
      - \*
      - \*
    * - Tomcat
      - tomcat-el-api-8.5.20.jar
      - tomcat-el-api-8.5.32.jar
      - \*
      - \*
      - \*
    * - 
      - tomcat-jsp-api-8.5.20.jar
      - tomcat-jsp-api-8.5.32.jar
      - \*
      - \*
      - \*
    * - 
      - tomcat-servlet-api-8.5.20.jar
      - tomcat-servlet-api-8.5.32.jar
      - \*
      - \*
      - \*


[Step 4]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
``$YOUR_ECLIPSE_WTP_PROJECT/testlib`` のjarファイルを更新(削除して追加)してください。

.. tabularcolumns:: |p{0.25\linewidth}|p{0.30\linewidth}|p{0.30\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 25 30 30 5 5 5

    * - ライブラリ名
      - 削除ファイル
      - 追加ファイル
      - Non
      - MB3
      - JPA
    * - Spring TestContext Framework
      - spring-test-4.3.14.RELEASE.jar
      - spring-test-5.0.8.RELEASE.jar
      - \*
      - \*
      - \*
    * - Tomcat Embed El
      - tomcat-embed-el-8.5.20.jar
      - tomcat-embed-el-8.5.32.jar
      - \*
      - \*
      - \*
    * - Gson
      - gson-2.8.1.jar
      - gson-2.8.5.jar
      - \*
      - \*
      - \*
    * - Apache HTTPClient
      - httpclient-4.5.3.jar
      - httpclient-4.5.6.jar
      - \*
      - \*
      - \*
    * - 
      - httpcore-4.4.6.jar
      - httpcore-4.4.10.jar
      - \*
      - \*
      - \*
    * - 
      - httpmime-4.5.3.jar
      - 
      - \*
      - \*
      - \*
    * - Jetty
      - jetty-io-9.4.6.v20170531.jar
      - 
      - \*
      - \*
      - \*
    * - 
      - jetty-util-9.4.6.v20170531.jar
      - 
      - \*
      - \*
      - \*
    * - Netty
      - netty-3.5.7.Final.jar
      - 
      - \*
      - \*
      - \*
    * - Objenesis
      - objenesis-2.5.1.jar
      - objenesis-2.6.jar
      - \*
      - \*
      - \*
    * - Selenium
      - selenium-api-2.53.1.jar
      - selenium-api-3.9.1.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-chrome-driver-2.53.1.jar
      - selenium-chrome-driver-3.9.1.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-firefox-driver-2.53.1.jar
      - selenium-firefox-driver-3.9.1.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-htmlunit-driver-2.53.1.jar
      - selenium-htmlunit-driver-3.9.1.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-ie-driver-2.53.1.jar
      - selenium-ie-driver-3.9.1.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-java-2.53.1.jar
      - selenium-java-3.9.1.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-leg-rc-2.53.1.jar
      - selenium-leg-rc-3.9.1.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-remote-driver-2.53.1.jar
      - selenium-remote-driver-3.9.1.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-safari-driver-2.53.1.jar
      - selenium-safari-driver-3.9.1.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-support-2.53.1.jar
      - selenium-support-3.9.1.jar
      - \*
      - \*
      - \*
    * - Webbit
      - websocket-api-9.4.6.v20170531.jar
      - 
      - \*
      - \*
      - \*
    * - 
      - websocket-client-9.4.6.v20170531.jar
      - 
      - \*
      - \*
      - \*
    * - 
      - websocket-common-9.4.6.v20170531.jar
      - 
      - \*
      - \*
      - \*

[Step 5]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
``$YOUR_ECLIPSE_WTP_PROJECT/libsrc`` のソース格納用jarファイルを更新(削除して追加)してください。

.. tabularcolumns:: |p{0.25\linewidth}|p{0.30\linewidth}|p{0.30\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 25 30 30 5 5 5

    * - ライブラリ名
      - 削除ファイル
      - 追加ファイル
      - Non
      - MB3
      - JPA
    * - TERASOLUNA Server Framework for Java (5.x) Common Library
      - terasoluna-gfw-common-5.4.1.RELEASE-sources.jar
      - terasoluna-gfw-common-5.5.0.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-jodatime-5.4.1.RELEASE-sources.jar
      - terasoluna-gfw-jodatime-5.5.0.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-security-web-5.4.1.RELEASE-sources.jar
      - terasoluna-gfw-security-web-5.5.0.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-5.4.1.RELEASE-sources.jar
      - terasoluna-gfw-web-5.5.0.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-jsp-5.4.1.RELEASE-sources.jar
      - terasoluna-gfw-web-jsp-5.5.0.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Spring Framework
      - spring-aop-4.3.14.RELEASE-sources.jar
      - spring-aop-5.0.8.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-aspects-4.3.14.RELEASE-sources.jar
      - spring-aspects-5.0.8.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-beans-4.3.14.RELEASE-sources.jar
      - spring-beans-5.0.8.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-context-4.3.14.RELEASE-sources.jar
      - spring-context-5.0.8.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-context-support-4.3.14.RELEASE-sources.jar
      - spring-context-support-5.0.8.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-core-4.3.14.RELEASE-sources.jar
      - spring-core-5.0.8.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-expression-4.3.14.RELEASE-sources.jar
      - spring-expression-5.0.8.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-jdbc-4.3.14.RELEASE-sources.jar
      - spring-jdbc-5.0.8.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-orm-4.3.14.RELEASE-sources.jar
      - spring-orm-5.0.8.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-tx-4.3.14.RELEASE-sources.jar
      - spring-tx-5.0.8.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-web-4.3.14.RELEASE-sources.jar
      - spring-web-5.0.8.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-webmvc-4.3.14.RELEASE-sources.jar
      - spring-webmvc-5.0.8.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Spring Data Commons
      - spring-data-commons-1.13.7.RELEASE-sources.jar
      - spring-data-commons-2.0.9.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Spring Data JPA
      - spring-data-jpa-1.11.7.RELEASE-sources.jar
      - spring-data-jpa-2.0.9.RELEASE-sources.jar
      - \
      - \
      - \*
    * - Spring Security
      - spring-security-acl-4.2.4.RELEASE-sources.jar
      - spring-security-acl-5.0.7.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-config-4.2.4.RELEASE-sources.jar
      - spring-security-config-5.0.7.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-core-4.2.4.RELEASE-sources.jar
      - spring-security-core-5.0.7.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-taglibs-4.2.4.RELEASE-sources.jar
      - spring-security-taglibs-5.0.7.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - 
      - spring-security-web-4.2.4.RELEASE-sources.jar
      - spring-security-web-5.0.7.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Spring TestContext Framework
      - spring-test-4.3.14.RELEASE-sources.jar
      - spring-test-5.0.8.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - MyBatis3
      - mybatis-3.4.5-sources.jar
      - mybatis-3.4.6-sources.jar
      - \
      - \*
      - \
    * - Hibernate
      - hibernate-core-5.0.12.Final-sources.jar
      - hibernate-core-5.2.17.Final-sources.jar
      - \
      - \
      - \*
    * - 
      - hibernate-entitymanager-5.0.12.Final-sources.jar
      - hibernate-entitymanager-5.2.17.Final-sources.jar
      - \
      - \
      - \*
    * - 
      - javassist-3.21.0-GA-sources.jar
      - javassist-3.22.0-GA-sources.jar
      - \
      - \
      - \*
    * - Spring Data JPA
      - spring-data-jpa-1.11.7.RELEASE-sources.jar
      - spring-data-jpa-2.0.9.RELEASE-sources.jar
      - \
      - \
      - \*
    * - AspectJ
      - aspectjrt-1.8.10-sources.jar
      - aspectjrt-1.8.13-sources.jar
      - \*
      - \*
      - \*
    * - 
      - aspectjweaver-1.8.10-sources.jar
      - aspectjweaver-1.8.13-sources.jar
      - \*
      - \*
      - \*
    * - Logback
      - logback-classic-1.1.11-sources.jar
      - logback-classic-1.2.3-sources.jar
      - \*
      - \*
      - \*
    * - 
      - logback-core-1.1.11-sources.jar
      - logback-core-1.2.3-sources.jar
      - \*
      - \*
      - \*
    * - Jackson
      - jackson-annotations-2.8.0-sources.jar
      - jackson-annotations-2.9.0-sources.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-core-2.8.10-sources.jar
      - jackson-core-2.9.6-sources.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-databind-2.8.10-sources.jar
      - jackson-databind-2.9.6-sources.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-joda-2.8.10-sources.jar
      - jackson-datatype-joda-2.9.6-sources.jar
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-jsr310-2.8.10-sources.jar
      - jackson-datatype-jsr310-2.9.6-sources.jar
      - \*
      - \*
      - \*
    * - Hibernate Validator
      - hibernate-validator-5.3.5.Final-sources.jar
      - hibernate-validator-5.4.2.Final-sources.jar
      - \*
      - \*
      - \*
    * - Jboss Logging
      - jboss-logging-3.3.1.Final-sources.jar
      - jboss-logging-3.3.2.Final-sources.jar
      - \*
      - \*
      - \*
    * - Apache Commons Lang
      - commons-lang3-3.5-sources.jar
      - commons-lang3-3.7-sources.jar
      - \*
      - \*
      - \*
    * - Tomcat
      - tomcat-el-api-8.5.20-sources.jar
      - tomcat-el-api-8.5.32-sources.jar
      - \*
      - \*
      - \*
    * - 
      - tomcat-jsp-api-8.5.20-sources.jar
      - tomcat-jsp-api-8.5.32-sources.jar
      - \*
      - \*
      - \*
    * - 
      - tomcat-servlet-api-8.5.20-sources.jar
      - tomcat-servlet-api-8.5.32-sources.jar
      - \*
      - \*
      - \*
    * - Tomcat Embed El
      - tomcat-embed-el-8.5.20-sources.jar
      - tomcat-embed-el-8.5.32-sources.jar
      - \*
      - \*
      - \*
    * - Gson
      - gson-2.8.1-sources.jar
      - gson-2.8.5-sources.jar
      - \*
      - \*
      - \*
    * - Apache HTTPClient
      - httpclient-4.5.3-sources.jar
      - httpclient-4.5.6-sources.jar
      - \*
      - \*
      - \*
    * - 
      - httpcore-4.4.6-sources.jar
      - httpcore-4.4.10-sources.jar
      - \*
      - \*
      - \*
    * - 
      - httpmime-4.5.3-sources.jar
      - 
      - \*
      - \*
      - \*
    * - Jetty
      - jetty-io-9.4.6.v20170531-sources.jar
      - 
      - \*
      - \*
      - \*
    * - 
      - jetty-util-9.4.6.v20170531-sources.jar
      - 
      - \*
      - \*
      - \*
    * - Netty
      - netty-3.5.7.Final-sources.jar
      - 
      - \*
      - \*
      - \*
    * - Objenesis
      - objenesis-2.5.1-sources.jar
      - objenesis-2.6-sources.jar
      - \*
      - \*
      - \*
    * - Selenium
      - selenium-api-2.53.1-sources.jar
      - selenium-api-3.9.1-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-chrome-driver-2.53.1-sources.jar
      - selenium-chrome-driver-3.9.1-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-firefox-driver-2.53.1-sources.jar
      - selenium-firefox-driver-3.9.1-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-htmlunit-driver-2.53.1-sources.jar
      - selenium-htmlunit-driver-3.9.1-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-ie-driver-2.53.1-sources.jar
      - selenium-ie-driver-3.9.1-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-java-2.53.1-sources.jar
      - selenium-java-3.9.1-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-leg-rc-2.53.1-sources.jar
      - selenium-leg-rc-3.9.1-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-remote-driver-2.53.1-sources.jar
      - selenium-remote-driver-3.9.1-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-safari-driver-2.53.1-sources.jar
      - selenium-safari-driver-3.9.1-sources.jar
      - \*
      - \*
      - \*
    * - 
      - selenium-support-2.53.1-sources.jar
      - selenium-support-3.9.1-sources.jar
      - \*
      - \*
      - \*
    * - Webbit
      - websocket-api-9.4.6.v20170531-sources.jar
      - 
      - \*
      - \*
      - \*
    * - 
      - websocket-client-9.4.6.v20170531-sources.jar
      - 
      - \*
      - \*
      - \*
    * - 
      - websocket-common-9.4.6.v20170531-sources.jar
      - 
      - \*
      - \*
      - \*

[Step 6]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

置換文字列を使用して、参照ライブラリを更新してください。

*  ``$YOUR_ECLIPSE_WTP_PROJECT/.classpath``
*  ``$YOUR_ECLIPSE_WTP_PROJECT/build.xml``

.. tabularcolumns:: |p{0.25\linewidth}|p{0.30\linewidth}|p{0.30\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|p{0.05\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 25 30 30 5 5 5

    * - ライブラリ名
      - 置換対象文字
      - 置換文字
      - Non
      - MB3
      - JPA
    * - TERASOLUNA Server Framework for Java (5.x) Common Library
      - terasoluna-gfw-common-5.4.1.RELEASE
      - terasoluna-gfw-common-5.5.0.RELEASE
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-jodatime-5.4.1.RELEASE
      - terasoluna-gfw-jodatime-5.5.0.RELEASE
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-security-web-5.4.1.RELEASE
      - terasoluna-gfw-security-web-5.5.0.RELEASE
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-5.4.1.RELEASE
      - terasoluna-gfw-web-5.5.0.RELEASE
      - \*
      - \*
      - \*
    * - 
      - terasoluna-gfw-web-jsp-5.4.1.RELEASE
      - terasoluna-gfw-web-jsp-5.5.0.RELEASE
      - \*
      - \*
      - \*
    * - Spring Framework
      - spring-aop-4.3.14.RELEASE
      - spring-aop-5.0.8.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-aspects-4.3.14.RELEASE
      - spring-aspects-5.0.8.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-beans-4.3.14.RELEASE
      - spring-beans-5.0.8.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-context-4.3.14.RELEASE
      - spring-context-5.0.8.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-context-support-4.3.14.RELEASE
      - spring-context-support-5.0.8.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-core-4.3.14.RELEASE
      - spring-core-5.0.8.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-expression-4.3.14.RELEASE
      - spring-expression-5.0.8.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-jdbc-4.3.14.RELEASE
      - spring-jdbc-5.0.8.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-orm-4.3.14.RELEASE
      - spring-orm-5.0.8.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-tx-4.3.14.RELEASE
      - spring-tx-5.0.8.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-web-4.3.14.RELEASE
      - spring-web-5.0.8.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-webmvc-4.3.14.RELEASE
      - spring-webmvc-5.0.8.RELEASE
      - \*
      - \*
      - \*
    * - Spring Data Commons
      - spring-data-commons-1.13.7.RELEASE
      - spring-data-commons-2.0.9.RELEASE
      - \*
      - \*
      - \*
    * - Spring Data JPA
      - spring-data-jpa-1.11.7.RELEASE
      - spring-data-jpa-2.0.9.RELEASE
      - \
      - \
      - \*
    * - Spring Security
      - spring-security-acl-4.2.4.RELEASE
      - spring-security-acl-5.0.7.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-security-config-4.2.4.RELEASE
      - spring-security-config-5.0.7.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-security-core-4.2.4.RELEASE
      - spring-security-core-5.0.7.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-security-taglibs-4.2.4.RELEASE
      - spring-security-taglibs-5.0.7.RELEASE
      - \*
      - \*
      - \*
    * - 
      - spring-security-web-4.2.4.RELEASE
      - spring-security-web-5.0.7.RELEASE
      - \*
      - \*
      - \*
    * - Spring TestContext Framework
      - spring-test-4.3.14.RELEASE
      - spring-test-5.0.8.RELEASE
      - \*
      - \*
      - \*
    * - MyBatis3
      - mybatis-3.4.5
      - mybatis-3.4.6
      - \*
      - \*
      - \*
    * - Hibernate
      - hibernate-core-5.0.12.Final
      - hibernate-core-5.0.17.Final
      - \
      - \
      - \*
    * - 
      - hibernate-entitymanager-5.0.12.Final
      - hibernate-entitymanager-5.0.17.Final
      - \
      - \
      - \*
    * - 
      - javassist-3.21.0-GA
      - javassist-3.22.0-GA
      - \
      - \
      - \*
    * - Spring Data JPA
      - spring-data-jpa-1.11.7.RELEASE
      - spring-data-jpa-2.0.9.RELEASE
      - \
      - \
      - \*
    * - AspectJ
      - aspectjrt-1.8.10
      - aspectjrt-1.8.13
      - \*
      - \*
      - \*
    * - 
      - aspectjweaver-1.8.10
      - aspectjweaver-1.8.13
      - \*
      - \*
      - \*
    * - Logback
      - logback-classic-1.1.11
      - logback-classic-1.2.3
      - \*
      - \*
      - \*
    * - 
      - logback-core-1.1.11
      - logback-core-1.2.3
      - \*
      - \*
      - \*
    * - Jackson
      - jackson-annotations-2.8.0
      - jackson-annotations-2.9.0
      - \*
      - \*
      - \*
    * - 
      - jackson-core-2.8.10
      - jackson-core-2.9.6
      - \*
      - \*
      - \*
    * - 
      - jackson-databind-2.8.10
      - jackson-databind-2.9.6
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-joda-2.8.10
      - jackson-datatype-joda-2.9.6
      - \*
      - \*
      - \*
    * - 
      - jackson-datatype-jsr310-2.8.10
      - jackson-datatype-jsr310-2.9.6
      - \*
      - \*
      - \*
    * - Hibernate Validator
      - hibernate-validator-5.3.5.Final
      - hibernate-validator-5.4.2.Final
      - \*
      - \*
      - \*
    * - Jboss Logging
      - jboss-logging-3.3.1.Final
      - jboss-logging-3.3.2.Final
      - \*
      - \*
      - \*
    * - Apache Commons Lang
      - commons-lang3-3.5
      - commons-lang3-3.7
      - \*
      - \*
      - \*
    * - Tomcat
      - tomcat-el-api-8.5.20
      - tomcat-el-api-8.5.32
      - \*
      - \*
      - \*
    * - 
      - tomcat-jsp-api-8.5.20
      - tomcat-jsp-api-8.5.32
      - \*
      - \*
      - \*
    * - 
      - tomcat-servlet-api-8.5.20
      - tomcat-servlet-api-8.5.32
      - \*
      - \*
      - \*
    * - Tomcat Embed El
      - tomcat-embed-el-8.5.20
      - tomcat-embed-el-8.5.32
      - \*
      - \*
      - \*
    * - Gson
      - gson-2.8.1
      - gson-2.8.5
      - \*
      - \*
      - \*
    * - Apache HTTPClient
      - httpclient-4.5.3
      - httpclient-4.5.6
      - \*
      - \*
      - \*
    * - 
      - httpcore-4.4.6
      - httpcore-4.4.10
      - \*
      - \*
      - \*
    * - 
      - httpmime-4.5.3
      - 
      - \*
      - \*
      - \*
    * - Jetty
      - jetty-io-9.4.6.v20170531
      - 
      - \*
      - \*
      - \*
    * - 
      - jetty-util-9.4.6.v20170531
      - 
      - \*
      - \*
      - \*
    * - Netty
      - netty-3.5.7.Final
      - 
      - \*
      - \*
      - \*
    * - Objenesis
      - objenesis-2.5.1
      - objenesis-2.6
      - \*
      - \*
      - \*
    * - Selenium
      - selenium-api-2.53.1
      - selenium-api-3.9.1
      - \*
      - \*
      - \*
    * - 
      - selenium-chrome-driver-2.53.1
      - selenium-chrome-driver-3.9.1
      - \*
      - \*
      - \*
    * - 
      - selenium-firefox-driver-2.53.1
      - selenium-firefox-driver-3.9.1
      - \*
      - \*
      - \*
    * - 
      - selenium-htmlunit-driver-2.53.1
      - selenium-htmlunit-driver-3.9.1
      - \*
      - \*
      - \*
    * - 
      - selenium-ie-driver-2.53.1
      - selenium-ie-driver-3.9.1
      - \*
      - \*
      - \*
    * - 
      - selenium-java-2.53.1
      - selenium-java-3.9.1
      - \*
      - \*
      - \*
    * - 
      - selenium-leg-rc-2.53.1
      - selenium-leg-rc-3.9.1
      - \*
      - \*
      - \*
    * - 
      - selenium-remote-driver-2.53.1
      - selenium-remote-driver-3.9.1
      - \*
      - \*
      - \*
    * - 
      - selenium-safari-driver-2.53.1
      - selenium-safari-driver-3.9.1
      - \*
      - \*
      - \*
    * - 
      - selenium-support-2.53.1
      - selenium-support-3.9.1
      - \*
      - \*
      - \*
    * - Webbit
      - websocket-api-9.4.6.v20170531
      - 
      - \*
      - \*
      - \*
    * - 
      - websocket-client-9.4.6.v20170531
      - 
      - \*
      - \*
      - \*
    * - 
      - websocket-common-9.4.6.v20170531
      - 
      - \*
      - \*
      - \*


.. __migration_overview_1.6.0_cloud_extension:

クラウド拡張版1.0.1から1.6.0への変更
--------------------------------------------------------------------------------

5.5.0への変更に伴い、クラウド拡張版が1.0.1から1.6.0へと変更となりました。

主な変更点は以下の通りです。


* spring-cloud-dependenciesをFinchley.SR1へ更新

.. update_spring_cloud_dependencies:
.. nnn:


.. _update_spring_cloud_dependencies:

spring-cloud-dependenciesをFinchley.SR1へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
spring-cloud-dependenciesをFinchley.SR1に更新しました。


1.0.1から1.6.0への移行手順
--------------------------------------------------------------------------------

移行手順は、以下の通りです。

 .. note:: **凡例**

    | **Required** : 手順の適用は必須
    | **Required by case** : 手順の適用は条件付きで必須
    | **Optional** : 手順の適用を推奨 (必要に応じて手順の適用を実施)
    | **-** : 手順の適用は必要なし

**[全般]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.75\linewidth}|p{0.15\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 75 15

    * - ステップ
      - 手順
      - Your Projects
    * - 1.
      - 依存ライブラリを更新
      - **Required**

**[Spring Boot]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.75\linewidth}|p{0.15\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 75 15

    * - ステップ
      - 手順
      - Your Projects
    * - 2.
      - ライブラリパスの修正
      - **Required**
    * - 3.
      - SecurityAutoConfigurationクラスの除外対応
      - **Required by case**
    * - 4.
      - WebMvcMetricsAutoConfigurationクラスの除外対応
      - **Required by case**
    * - 5.
      - ActuatorのProduction-ready化に伴う修正
      - **Required by case**

**[Spring Cloud AWS]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.75\linewidth}|p{0.15\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 75 15

    * - ステップ
      - 手順
      - Your Projects
    * - 6.
      - ResourcePatternResolverの定義方法変更に伴う修正
      - **Required by case**
    * - 7.
      - CloudWatchMetricPropertiesの仕様変更に伴う修正
      - **Required by case**

**[Spring Session]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.75\linewidth}|p{0.15\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 75 15

    * - ステップ
      - 手順
      - Your Projects
    * - 8.
      - アーティファクト変更に伴うdependency定義の修正
      - **Required by case**
    * - 9.
      - Spring Securityとの併用で発生するタイムアウト検知不具合に対する修正
      - **Required by case**

**[Spring Data]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.75\linewidth}|p{0.15\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 75 15

    * - ステップ
      - 手順
      - Your Projects
    * - 10.
      - spring-boot-starter-data-redisの依存ライブラリ変更に伴う修正
      - **Required by case**
    * - 11.
      - Bean定義変更に伴う修正
      - **Required by case**
    * - 12.
      - CrudRepositoryの仕様変更に伴う修正
      - **Required by case**

**[Spring Data DynamoDB]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.75\linewidth}|p{0.15\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 75 15

    * - ステップ
      - 手順
      - Your Projects
    * - 13.
      - Spring Bootと互換性のあるversionに修正
      - **Required by case**

**[Spring JMS]**

.. tabularcolumns:: |p{0.10\linewidth}|p{0.75\linewidth}|p{0.15\linewidth}|
.. list-table::
    :header-rows: 1
    :widths: 10 75 15

    * - ステップ
      - 手順
      - Your Projects
    * - 14.
      - Amazon SQSがサポートするJMSのversionに合わせた修正
      - **Required by case**


[Step 1] 依存ライブラリを更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

親プロジェクトのpomファイルについて ``spring-cloud-dependencies`` の ``version`` を ``Finchley.SR1`` に修正してください。

* (``$YOUR_MULTIPLE_PROJECT_ROOT/pom.xml``)

.. code-block:: xml

    <!-- omitted -->
    <dependencyManagement>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>Finchley.SR1</version>                    <!-- ### 修正箇所 ### -->
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencyManagement>
    <!-- omitted -->


[Step 2] ライブラリパスの修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Bootのエントリポイントである ``Bootstrap.java`` について ``WebMvcAutoConfiguration`` と ``SpringBootServletInitializer`` のライブラリパスが変更となっているため以下のように修正してください。

.. code-block:: java

    <!-- omitted -->
    package com.example.xxx.app;

    import org.springframework.boot.autoconfigure.EnableAutoConfiguration;
    import org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration;
    import org.springframework.boot.autoconfigure.jmx.JmxAutoConfiguration;
    import org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration;                    <!-- ### 修正箇所 ### -->
    import org.springframework.boot.builder.SpringApplicationBuilder;
    import org.springframework.boot.web.servlet.support.SpringBootServletInitializer;                    <!-- ### 修正箇所 ### -->
    import org.springframework.context.annotation.ImportResource;

    @ImportResource({ "classpath*:META-INF/spring/applicationContext.xml", "classpath*:META-INF/spring/spring-security.xml",
                      "classpath*:/META-INF/spring/spring-mvc.xml"})

    @EnableAutoConfiguration(exclude = { DataSourceAutoConfiguration.class,
                                          JmxAutoConfiguration.class, WebMvcAutoConfiguration.class })

    public class Bootstrap extends SpringBootServletInitializer {

        @Override
        protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {
            setRegisterErrorPageFilter(false);
            return application.sources(Bootstrap.class);
        }
    }
    <!-- omitted -->

[Step 3] SecurityAutoConfigurationクラスの除外対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Spring Securityを利用する際、 ``SecurityAutoConfiguration`` が有効である場合にXMLで正しく定義していてもBean定義エラーとなります。
本事象を回避するために以下のように ``SecurityAutoConfiguration`` をexcludeしてください。

.. code-block:: java

    <!-- omitted -->
    package com.example.xxx.app;

    import org.springframework.boot.autoconfigure.EnableAutoConfiguration;
    import org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration;
    import org.springframework.boot.autoconfigure.jmx.JmxAutoConfiguration;
    import org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration;
    import org.springframework.boot.builder.SpringApplicationBuilder;
    import org.springframework.boot.web.servlet.support.SpringBootServletInitializer;
    import org.springframework.context.annotation.ImportResource;
    import org.springframework.boot.autoconfigure.security.servlet.SecurityAutoConfiguration;                    <!-- ### 修正箇所 ### -->

    @ImportResource({ "classpath*:META-INF/spring/applicationContext.xml", "classpath*:META-INF/spring/spring-security.xml",
                      "classpath*:/META-INF/spring/spring-mvc.xml"})

    @EnableAutoConfiguration(exclude = { DataSourceAutoConfiguration.class,
                                          JmxAutoConfiguration.class, WebMvcAutoConfiguration.class,
                                          SecurityAutoConfiguration.class })                    <!-- ### 修正箇所 ### -->

    public class Bootstrap extends SpringBootServletInitializer {

        @Override
        protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {
            setRegisterErrorPageFilter(false);
            return application.sources(Bootstrap.class);
        }
    }
    <!-- omitted -->


[Step 4] WebMvcMetricsAutoConfigurationクラスの除外対応
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

ヘルスチェックを利用している（ ``Spring Boot Actuator`` が有効である）場合、 ``CharacterEncodingFilter`` よりも先に ``WebMvcMetricsFilter`` が適用されてしまい正しくエンコードできない不具合が発生します。
本事象を回避するために以下のように ``WebMvcMetricsAutoConfiguration`` をexcludeしてください。

.. code-block:: java

    <!-- omitted -->
    package com.example.xxx.app;

    import org.springframework.boot.autoconfigure.EnableAutoConfiguration;
    import org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration;
    import org.springframework.boot.autoconfigure.jmx.JmxAutoConfiguration;
    import org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration;
    import org.springframework.boot.builder.SpringApplicationBuilder;
    import org.springframework.boot.web.servlet.support.SpringBootServletInitializer;
    import org.springframework.context.annotation.ImportResource;
    import org.springframework.boot.autoconfigure.security.servlet.SecurityAutoConfiguration;
    import org.springframework.boot.actuate.autoconfigure.metrics.web.servlet.WebMvcMetricsAutoConfiguration;                    <!-- ### 修正箇所 ### -->

    @ImportResource({ "classpath*:META-INF/spring/applicationContext.xml", "classpath*:META-INF/spring/spring-security.xml",
                      "classpath*:/META-INF/spring/spring-mvc.xml"})

    @EnableAutoConfiguration(exclude = { DataSourceAutoConfiguration.class,
                                          JmxAutoConfiguration.class, WebMvcAutoConfiguration.class,
                                          SecurityAutoConfiguration.class, WebMvcMetricsAutoConfiguration })                    <!-- ### 修正箇所 ### -->

    public class Bootstrap extends SpringBootServletInitializer {

        @Override
        protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {
            setRegisterErrorPageFilter(false);
            return application.sources(Bootstrap.class);
        }
    }
    <!-- omitted -->


[Step 5] ActuatorのProduction-ready化に伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

ActuatorのProduction-ready化に伴いプロパティ定義が大きく変更となっています。

base-pathを変更する際は ``management.endpoints.web.base-path`` に設定してください。

.. code-block:: properties

    <!-- omitted -->
    spring:
      application:
        name: xxx
    management:
      endpoints:
        web:
          base-path: /management                    <!-- ### 修正箇所 ### -->
    <!-- omitted -->

「Spring Boot Actuatorの処理結果ステータス」で詳細情報を取得するために ``management.endpoint.health.show-details`` に ``ALWAYS`` を設定してください。

.. code-block:: properties

    <!-- omitted -->
    spring:
      application:
        name: xxx
    management:
      endpoints:
        web:
          base-path: /management
      endpoint:
        health:
          show-details: ALWAYS                    <!-- ### 修正箇所 ### -->
    <!-- omitted -->

[Step 6] ResourcePatternResolverの定義方法変更に伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

S3内のAntパターンによるオブジェクト検索を行う際の ``ResourcePatternResolver`` の定義方法が変更となりました。
以下のように ``resourcePatternResolver`` に対し ``PathMatchingSimpleStorageResourcePatternResolver`` でラップするよう修正してください。

.. code-block:: java

    <!-- omitted -->
    private ResourcePatternResolver resourcePatternResolver;

    @Inject                    <!-- ### 追加箇所ここから ### -->
    public void setupResolver(ApplicationContext applicationContext, AmazonS3 amazonS3){
        this.resourcePatternResolver = new PathMatchingSimpleStorageResourcePatternResolver(amazonS3, applicationContext);
    }                    <!-- ### 追加箇所ここまで ### -->

    <!-- omitted -->
    Resource[] result = resourcePatternResolver.getResources("s3://myBucket/*");
    <!-- omitted -->


[Step 7] CloudWatchMetricPropertiesの仕様変更に伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

カスタムメトリクスの実装例で利用していた ``CloudWatchMetricProperties`` について、バージョンアップに伴いライブラリパスやクラス名、取得できるプロパティの変更が発生しており、
アプリケーションのプロパティを取得することでも同様処理が可能なことから ``CloudWatchMetricProperties`` の利用を廃止しました。
これに伴い、カスタムメトリクスの実装例を以下のようにアプリケーションのプロパティから取得するよう修正しています。

.. code-block:: java

    <!-- omitted -->
    @ConfigurationProperties(prefix = "custom.metric")
    public class CloudWatchMetricSender implements InitializingBean {

        @Value("${cloud.aws.cloudwatch.region:}")
        String region;

        @Value("${spring.application.name:autoScalingGroupName}")
        String autoScalingGroupName;

        @Value("${cloud.aws.cloudwatch.namespace:}")                    <!-- ### 修正箇所 ### -->
        String namespace;

        private AmazonCloudWatch amazonCloudWatch;

        private String instanceId;

        <!-- omitted -->

        @Scheduled(fixedRate = 5000)
        public void sendCloudWatch() {

            <!-- omitted -->

            PutMetricDataRequest request = new PutMetricDataRequest()
                    .withNamespace(namespace)                    <!-- ### 修正箇所 ### -->
                    .withMetricData(
                            // Used
                            new MetricDatum().withDimensions(InstanceIdDimension,
                                    AutoScalingGroupNameDimension).withMetricName(
                                    "HeapMemory.Used").withUnit(
                                    StandardUnit.Bytes.toString()).withValue(
            <!-- omitted -->



[Step 8] アーティファクト変更に伴うdependency定義の修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Spring Sessionのdependencyについて、バージョンアップに伴いアーティファクトの変更が発生しました。
具体的には以下のように修正してください。

.. code-block:: xml

    <!-- omitted -->
    <dependencies>
        <dependency>
            <groupId>org.springframework.session</groupId>
            <artifactId>spring-session-core</artifactId>                    <!-- ### 修正箇所 ### -->
        </dependency>
    </dependencies>
    <!-- omitted -->


[Step 9] Spring Securityとの併用で発生するタイムアウト検知不具合に対する修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

``spring-session-core`` の ``2.0.5.RELEASE`` には、Spring Securityと併用した場合に セッションタイムアウトを検知できないバグが存在しています。
本事象を回避するため以下のように ``version`` を ``2.1.1.RELEASE`` に指定してください。

.. code-block:: xml

    <!-- omitted -->
    <dependencies>
        <dependency>
            <groupId>org.springframework.session</groupId>
            <artifactId>spring-session-core</artifactId>
            <version>2.1.1.RELEASE</version>                    <!-- ### 修正箇所 ### -->
        </dependency>
    </dependencies>
    <!-- omitted -->


[Step 10] spring-boot-starter-data-redisの依存ライブラリ変更に伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

``spring-boot-starter-data-redis`` の仕様変更に伴い利用を廃止しました。
そのためRedisを利用する際の依存ライブラリ定義が変更となります。

セッション外部管理を利用する場合は以下のように修正してください。

.. code-block:: xml

    <!-- omitted -->
    <dependencies>
        <dependency>
            <groupId>org.springframework.session</groupId>
            <artifactId>spring-session-data-redis</artifactId>
        </dependency>
        <dependency>
            <groupId>redis.clients</groupId>
            <artifactId>jedis</artifactId>
        </dependency>
    </dependencies>
    <!-- omitted -->


キャッシュの抽象化を利用する場合は以下のように修正してください。（または上記と同様でも動作します。）

.. code-block:: xml

    <!-- omitted -->
    <dependencies>
        <dependency>
            <groupId>org.springframework.data</groupId>
            <artifactId>spring-data-redis</artifactId>
        </dependency>
        <dependency>
            <groupId>redis.clients</groupId>
            <artifactId>jedis</artifactId>
        </dependency>
    </dependencies>
    <!-- omitted -->



[Step 11] Bean定義変更に伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Redisを使用したキャッシュマネージャーのBean定義が、バージョンアップに伴い変更となりました。
キャッシュマネージャーを利用する際は以下のようにBean定義を修正してください。

.. code-block:: xml

    <!-- omitted -->
    <bean id="cacheManager"
        class="org.springframework.data.redis.cache.RedisCacheManager"
        factory-method="create"
        c:connection-factory-ref="redisConnectionFactory"
        p:transaction-aware="true" />
    <bean id="redisConnectionFactory"
        class="org.springframework.data.redis.connection.jedis.JedisConnectionFactory"
        p:host-name="${spring.redis.host}" p:port="${spring.redis.port}" />
    <!-- omitted -->

また、上記修正に伴いプロパティ(yml)に以下を追加してください。

.. code-block:: properties

    <!-- omitted -->
    spring:
      redis:
        host: 【RedisのIP】
        port: 【Redisのポート】
    <!-- omitted -->


[Step 12] CrudRepositoryの仕様変更に伴う修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

``org.springframework.data.repository.CrudRepository`` の ``findOne`` メソッドが ``findById`` に変更となりました。
この変更に伴い ``CrudRepository`` を継承しているクラスは以下のように修正が必要です。

.. code-block:: java

    package com.example.xxx.domain.common.shard.repository;

    import org.socialsignin.spring.data.dynamodb.repository.EnableScan;
    import org.springframework.data.repository.CrudRepository;
    import com.example.xxx.domain.common.shard.model.ShardingAccount;

    @EnableScan
    public interface AccountShardKeyRepository extends CrudRepository<ShardingAccount, String> {
      @Override
      @Cacheable(key = "'shardid/' + #a0")
      Optional<ShardingAccount> findById(String id);                    <!-- ### 修正箇所 ### -->
      <!-- omitted -->
    }


テーブルデータに対応したエンティティクラスは以下のように

また、 ``findById`` への変更に伴いインターフェースを実装しているクラスでは以下のように修正が必要です。

.. code-block:: java


[Step 13] Spring Bootと互換性のあるversionに修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

DynamoDBへアクセスするシャードキーリポジトリの設定について、Spring Bootのバージョンアップに伴い ``spring-data-dynamodb`` の ``version`` を ``5.0.3`` に変更する必要があります。

.. code-block:: xml

    <!-- omitted -->
    <dependency>
        <groupId>com.github.derjust</groupId>
        <artifactId>spring-data-dynamodb</artifactId>
        <version>5.0.3</version>                    <!-- ### 修正箇所 ### -->
    </dependency>
    <!-- omitted -->



[Step 14] Amazon SQSがサポートするJMSのversionに合わせた修正
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

``terasoluna-gfw-parent`` のバージョンアップに伴い ``spring-jms`` のバージョンが ``5.0.8.RELEASE`` に上がります。
しかし、クラウド拡張版で紹介しているAmazon SQSではJMS1.1までしかサポートしておらず、今回のバージョンを適用することでサポート範囲外となってしまいます。
これを避けるため、クラウド拡張版では明示的に ``spring-jms`` の ``version`` を ``4.3.14.RELEASE`` に指定する必要があります。

.. code-block:: xml

    <!-- omitted -->
    <dependencies>
         <dependency>
             <groupId>org.springframework</groupId>
             <artifactId>spring-jms</artifactId>
             <version>4.3.14.RELEASE</version>                    <!-- ### 修正箇所 ### -->
         </dependency>
         <dependency>
             <groupId>com.amazonaws</groupId>
             <artifactId>amazon-sqs-java-messaging-lib</artifactId>
             <version>1.0.1</version>
         </dependency>
     </dependencies>
    <!-- omitted -->

