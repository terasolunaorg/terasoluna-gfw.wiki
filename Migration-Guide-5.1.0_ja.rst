5.0.1から5.1.0への移行ガイド
================================================================================

.. only:: html

 .. contents:: 目次
    :depth: 2
    :local:

5.1.0での主な変更点
--------------------------------------------------------------------------------

5.1.0での主な変更点は以下の通りです。

* Spring Frameworkを4.4.2へ更新
* Spring Securityを4.0.3へ更新
* Spring IO Platformを2.0.1へ更新


Spring Frameworkを4.2.4.RELEASEへ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
TODO: reason why

Spring Securityを4.0.3へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
TODO: reason why


Spring IO Platformを2.0.1へ更新
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
5.1.0から、Spring IO Platformを2.0.1.RELEASEへ更新しました。

* Spring Frameworkを4.2.4.RELEASEへ更新
* Spring Securityを4.0.3.RELEASEへ更新
* Spring Data Commonsを1.11.1.RELEASEへ更新
* Spring Data JPAを1.9.1.RELEASEへ更新
* AspectJを1.8.7へ更新
* Jacksonを2.6.4へ更新
* SLF4Jを1.7.13へ更新
* Hibernate ORMを4.3.11.Finalへ更新
* Hibernate Validatorを5.2.2.Finalへ更新
* Jboss Loggingを3.3.0.Finalへ更新
* Joda Timeを2.8.2へ更新
* Apache Commons Dbcp2を2.1.1へ更新
* Apache Commons Pool2を2.4.2へ更新
* Apache Commons Collectionsを3.2.2へ更新


5.0.1から5.1.0への移行手順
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
      - TODO:何かあれば
      - Optional
      - Optional
      - Optional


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
      - 5.0.1.RELEASE
      - **5.1.0.RELEASE**
      -
    * - Spring Framework
      - 4.1.7.RELEASE
      - **4.2.4.RELEASE**
      -
    * - Spring Security
      - 3.2.7.RELEASE
      - **4.0.3.RELEASE**
      -
    * - Spring Data Commons
      - 1.9.3.RELEASE
      - **1.11.1.RELEASE**
      -
    * - Spring Data JPA
      - 1.7.3.RELEASE
      - **1.9.1.RELEASE**
      -
    * - Hibernate ORM
      - 4.3.10.Final
      - **4.3.11.Final**
      -
    * - Hibernate Validator
      - 5.1.3.Final
      - **5.2.2.Final**
      -
    * - AspectJ
      - 1.8.6
      - **1.8.7**
      -
    * - SLF4J
      - 1.7.12
      - **1.7.13**
      -
    * - Jackson
      - 2.4.6
      - **2.6.4**
      -
    * - Jboss Logging
      - 3.1.3
      - **3.3.0**
      -
    * - Joda Time
      - 2.5
      - **2.8.2**
      -
    * - Apache Commons Dbcp2
      - 2.0.1
      - **2.1.1**
      -
    * - Apache Commons Pool2
      - 2.2
      - **2.4.2**
      -
    * - Apache Commons Collections
      - 3.2.1
      - **3.2.2**
      -

**[Procedure's required cases]**

この手順の適用は必須です。
この更新を適用すると、二つのセキュリティ脆弱性と共通ライブラリのバグが解決されます。

[Step 1-1] Maven Multiple Projectsを利用している場合
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

この更新手順は、`mvn archetype <https://github.com/terasolunaorg/terasoluna-gfw-web-multi-blank>`_
を使用して作成したプロジェクト向けです。

親プロジェクトのpomファイルを更新してください。
(``$YOUR_MULTIPLE_PROJECT_ROOT/pom.xml``)

.. code-block:: xml

    <!-- omitted -->
    <parent>
        <groupId>org.terasoluna.gfw</groupId>
        <artifactId>terasoluna-gfw-parent</artifactId>
        <version>5.1.0.RELEASE</version> <!-- ### 編集が必要 ### -->
    </parent>
    <!-- omitted -->

[Step 1-2] Maven Single Projectを利用している場合
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

この更新手順は、`mvn archetype <https://github.com/terasolunaorg/terasoluna-gfw-web-blank>`_
を使用して作成したプロジェクト、又は `release site <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/>`_
からダウンロードしたプロジェクト向けです。

プロジェクトのpomファイルを更新してください。 (``$YOUR_SINGLE_PROJECT/pom.xml``)

.. code-block:: xml

    <!-- omitted -->
    <parent>
        <groupId>org.terasoluna.gfw</groupId>
        <artifactId>terasoluna-gfw-parent</artifactId>
        <version>5.1.0.RELEASE</version> <!-- ### 編集が必要 ### -->
    </parent>
    <!-- omitted -->

[Step 1-3] Eclipse WTP Projectを利用している場合
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

この更新手順は、`release site <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/>`_
からダウンロードしたEclipse WTPプロジェクト向けです。

更新手順は、`Eclipse WTP Project使用時のライブラリ更新 <#eclipse-wtp-project%E4%BD%BF%E7%94%A8%E6%99%82%E3%81%AE%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%E6%9B%B4%E6%96%B0>`_ を参照してください。



5.1.0用のAppendix
--------------------------------------------------------------------------------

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
`Eclipse WTP Project of 5.1.0.RELEASE <https://github.com/terasolunaorg/terasoluna-gfw-web-blank/releases/tag/5.1.0.RELEASE>`_ をダウンロードしてください。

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
      - terasoluna-gfw-common-5.0.1.RELEASE.jar
      - terasoluna-gfw-common-5.1.0.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-web-5.0.1.RELEASE.jar
      - terasoluna-gfw-web-5.1.0.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-security-core-5.0.1.RELEASE.jar
      - terasoluna-gfw-security-core-5.1.0.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-security-web-5.0.1.RELEASE.jar
      - terasoluna-gfw-security-web-5.1.0.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-mybatis3-5.0.1.RELEASE.jar
      - terasoluna-gfw-mybatis3-5.1.0.RELEASE.jar
      -
      - \*
      -
    * -
      - terasoluna-gfw-jpa-5.0.1.RELEASE.jar
      - terasoluna-gfw-jpa-5.1.0.RELEASE.jar
      -
      -
      - \*
    * -
      - terasoluna-gfw-jodatime-5.0.1.RELEASE.jar
      - terasoluna-gfw-jodatime-5.1.0.RELEASE.jar
      - \*
      - \*
      - \*
    * - Spring Framework
      - spring-aop-4.1.7.RELEASE.jar
      - spring-aop-4.2.4.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-aspects-4.1.7.RELEASE.jar
      - spring-aspects-4.2.4.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-beans-4.1.7.RELEASE.jar
      - spring-beans-4.2.4.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-context-4.1.7.RELEASE.jar
      - spring-context-4.2.4.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-context-support-4.1.7.RELEASE.jar
      - spring-context-support-4.2.4.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-core-4.1.7.RELEASE.jar
      - spring-core-4.2.4.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-expression-4.1.7.RELEASE.jar
      - spring-expression-4.2.4.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-jdbc-4.1.7.RELEASE.jar
      - spring-jdbc-4.2.4.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-orm-4.1.7.RELEASE.jar
      - spring-orm-4.2.4.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-tx-4.1.7.RELEASE.jar
      - spring-tx-4.2.4.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-web-4.1.7.RELEASE.jar
      - spring-web-4.2.4.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-webmvc-4.1.7.RELEASE.jar
      - spring-webmvc-4.2.4.RELEASE.jar
      - \*
      - \*
      - \*
    * - Spring Data Commons
      - spring-data-commons-1.9.3.RELEASE.jar
      - spring-data-commons-1.11.1.RELEASE.jar
      - \*
      - \*
      - \*
    * - Spring Security
      - spring-security-acl-3.2.7.RELEASE.jar
      - spring-security-acl-4.0.3.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-config-3.2.7.RELEASE.jar
      - spring-security-config-4.0.3.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-core-3.2.7.RELEASE.jar
      - spring-security-core-4.0.3.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-taglibs-3.2.7.RELEASE.jar
      - spring-security-taglibs-4.0.3.RELEASE.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-web-3.2.7.RELEASE.jar
      - spring-security-web-4.0.3.RELEASE.jar
      - \*
      - \*
      - \*
    * - Spring Data JPA
      - spring-data-jpa-1.7.3.RELEASE.jar
      - spring-data-jpa-1.9.1.RELEASE.jar
      -
      -
      - \*
    * - Hibernate Validator
      - hibernate-validator-5.1.3.Final.jar
      - hibernate-validator-5.2.2.Final.jar
      -
      -
      - \*
    * -
      - hibernate-entitymanager-4.3.10.Final.jar
      - hibernate-entitymanager-4.3.11.Final.jar
      -
      -
      - \*
    * - AspectJ
      - aspectjrt-1.8.6.jar
      - aspectjrt-1.8.7.jar
      - \*
      - \*
      - \*
    * -
      - aspectjweaver-1.8.6.jar
      - aspectjweaver-1.8.7.jar
      - \*
      - \*
      - \*
    * - SLF4J
      - jcl-over-slf4j-1.7.12.jar
      - jcl-over-slf4j-1.7.13.jar
      - \*
      - \*
      - \*
    * -
      - slf4j-api-1.7.12.jar
      - slf4j-api-1.7.13.jar
      - \*
      - \*
      - \*
    * - Jackson
      - jackson-annotations-2.4.6.jar
      - jackson-annotations-2.6.4.jar
      - \*
      - \*
      - \*
    * -
      - jackson-core-2.4.6.jar
      - jackson-core-2.6.4.jar
      - \*
      - \*
      - \*
    * -
      - jackson-databind-2.4.6.jar
      - jackson-databind-2.6.4.jar
      - \*
      - \*
      - \*
    * -
      - jackson-datatype-joda-2.4.6.jar
      - jackson-datatype-joda-2.6.4.jar
      - \*
      - \*
      - \*
    * - Jboss Logging
      - jboss-logging-3.1.3.Final.jar
      - jboss-logging-3.3.0.Final.jar
      - \*
      - \*
      - \*
    * - Joda Time
      - joda-time-2.5.jar
      - joda-time-2.8.2.jar
      - \*
      - \*
      - \*
    * - Apache Commons Dbcp2
      - commons-dbcp2-2.0.1.jar
      - commons-dbcp2-2.1.1.jar
      - \*
      - \*
      - \*
    * - Apache Commons Pool2
      - commons-pool2-2.2.jar
      - commons-pool2-2.4.2.jar
      - \*
      - \*
      - \*
    * - Apache Commons Collections
      - commons-collections-3.2.1.jar
      - commons-collections-3.2.2.jar
      - \*
      - \*
      - \*

[Step 4]
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
``$YOUR_ECLIPSE_WTP_PROJECT/src/main/webapp/WEB-INF/libsrc`` のソース格納用jarファイルを更新(削除して追加)してください。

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
      - terasoluna-gfw-common-5.0.1.RELEASE-sources.jar
      - terasoluna-gfw-common-5.1.0.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-web-5.0.1.RELEASE-sources.jar
      - terasoluna-gfw-web-5.1.0.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-security-core-5.0.1.RELEASE-sources.jar
      - terasoluna-gfw-security-core-5.1.0.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-security-web-5.0.1.RELEASE-sources.jar
      - terasoluna-gfw-security-web-5.1.0.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-mybatis3-5.0.1.RELEASE-sources.jar
      - terasoluna-gfw-mybatis3-5.1.0.RELEASE-sources.jar
      -
      - \*
      -
    * -
      - terasoluna-gfw-jpa-5.0.1.RELEASE-sources.jar
      - terasoluna-gfw-jpa-5.1.0.RELEASE-sources.jar
      -
      -
      - \*
    * -
      - terasoluna-gfw-jodatime-5.0.1.RELEASE-sources.jar
      - terasoluna-gfw-jodatime-5.1.0.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Spring Framework
      - spring-aop-4.1.7.RELEASE-sources.jar
      - spring-aop-4.2.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-aspects-4.1.7.RELEASE-sources.jar
      - spring-aspects-4.2.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-beans-4.1.7.RELEASE-sources.jar
      - spring-beans-4.2.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-context-4.1.7.RELEASE-sources.jar
      - spring-context-4.2.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-context-support-4.1.7.RELEASE-sources.jar
      - spring-context-support-4.2.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-core-4.1.7.RELEASE-sources.jar
      - spring-core-4.2.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-expression-4.1.7.RELEASE-sources.jar
      - spring-expression-4.2.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-jdbc-4.1.7.RELEASE-sources.jar
      - spring-jdbc-4.2.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-orm-4.1.7.RELEASE-sources.jar
      - spring-orm-4.2.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-tx-4.1.7.RELEASE-sources.jar
      - spring-tx-4.2.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-web-4.1.7.RELEASE-sources.jar
      - spring-web-4.2.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-webmvc-4.1.7.RELEASE-sources.jar
      - spring-webmvc-4.2.4.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Spring Data Commons
      - spring-data-commons-1.9.3.RELEASE-sources.jar
      - spring-data-commons-1.11.1.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Spring Security
      - spring-security-acl-3.2.7.RELEASE-sources.jar
      - spring-security-acl-4.0.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-config-3.2.7.RELEASE-sources.jar
      - spring-security-config-4.0.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-core-3.2.7.RELEASE-sources.jar
      - spring-security-core-4.0.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-taglibs-3.2.7.RELEASE-sources.jar
      - spring-security-taglibs-4.0.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * -
      - spring-security-web-3.2.7.RELEASE-sources.jar
      - spring-security-web-4.0.3.RELEASE-sources.jar
      - \*
      - \*
      - \*
    * - Spring Data JPA
      - spring-data-jpa-1.7.3.RELEASE-sources.jar
      - spring-data-jpa-1.9.1.RELEASE-sources.jar
      -
      -
      - \*
    * - Hibernate Validator
      - hibernate-validator-5.1.3.Final-sources.jar
      - hibernate-validator-5.2.2.Final-sources.jar
      -
      -
      - \*
    * -
      - hibernate-entitymanager-4.3.10.Final-sources.jar
      - hibernate-entitymanager-4.3.11.Final-sources.jar
      -
      -
      - \*
    * - AspectJ
      - aspectjrt-1.8.6-sources.jar
      - aspectjrt-1.8.7-sources.jar
      - \*
      - \*
      - \*
    * -
      - aspectjweaver-1.8.6-sources.jar
      - aspectjweaver-1.8.7-sources.jar
      - \*
      - \*
      - \*
    * - SLF4J
      - jcl-over-slf4j-1.7.12-sources.jar
      - jcl-over-slf4j-1.7.13-sources.jar
      - \*
      - \*
      - \*
    * -
      - slf4j-api-1.7.12-sources.jar
      - slf4j-api-1.7.13-sources.jar
      - \*
      - \*
      - \*
    * - Jackson
      - jackson-annotations-2.4.6-sources.jar
      - jackson-annotations-2.6.4-sources.jar
      - \*
      - \*
      - \*
    * -
      - jackson-core-2.4.6-sources.jar
      - jackson-core-2.6.4-sources.jar
      - \*
      - \*
      - \*
    * -
      - jackson-databind-2.4.6-sources.jar
      - jackson-databind-2.6.4-sources.jar
      - \*
      - \*
      - \*
    * -
      - jackson-datatype-joda-2.4.6-sources.jar
      - jackson-datatype-joda-2.6.4-sources.jar
      - \*
      - \*
      - \*
    * - Jboss Logging
      - jboss-logging-3.1.3.Final-sources.jar
      - jboss-logging-3.3.0.Final-sources.jar
      - \*
      - \*
      - \*
    * - Joda Time
      - joda-time-2.5-sources.jar
      - joda-time-2.8.2-sources.jar
      - \*
      - \*
      - \*
    * - Apache Commons Dbcp2
      - commons-dbcp2-2.0.1-sources.jar
      - commons-dbcp2-2.1.1-sources.jar
      - \*
      - \*
      - \*
    * - Apache Commons Pool2
      - commons-pool2-2.2-sources.jar
      - commons-pool2-2.4.2-sources.jar
      - \*
      - \*
      - \*
    * - Apache Commons Collections
      - commons-collections-3.2.1-sources.jar
      - commons-collections-3.2.2-sources.jar
      - \*
      - \*
      - \*

[Step 5]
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
      - terasoluna-gfw-common-5.0.1.RELEASE
      - terasoluna-gfw-common-5.1.0.RELEASE
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-web-5.0.1.RELEASE
      - terasoluna-gfw-web-5.1.0.RELEASE
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-security-core-5.0.1.RELEASE
      - terasoluna-gfw-security-core-5.1.0.RELEASE
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-security-web-5.0.1.RELEASE
      - terasoluna-gfw-security-web-5.1.0.RELEASE
      - \*
      - \*
      - \*
    * -
      - terasoluna-gfw-mybatis3-5.0.1.RELEASE
      - terasoluna-gfw-mybatis3-5.1.0.RELEASE
      -
      - \*
      -
    * -
      - terasoluna-gfw-jpa-5.0.1.RELEASE
      - terasoluna-gfw-jpa-5.1.0.RELEASE
      -
      -
      - \*
    * -
      - terasoluna-gfw-jodatime-5.0.1.RELEASE
      - terasoluna-gfw-jodatime-5.1.0.RELEASE
      - \*
      - \*
      - \*
    * - Spring Framework
      - spring-aop-4.1.7.RELEASE
      - spring-aop-4.2.4.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-aspects-4.1.7.RELEASE
      - spring-aspects-4.2.4.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-beans-4.1.7.RELEASE
      - spring-beans-4.2.4.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-context-4.1.7.RELEASE
      - spring-context-4.2.4.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-context-support-4.1.7.RELEASE
      - spring-context-support-4.2.4.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-core-4.1.7.RELEASE
      - spring-core-4.2.4.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-expression-4.1.7.RELEASE
      - spring-expression-4.2.4.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-jdbc-4.1.7.RELEASE
      - spring-jdbc-4.2.4.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-orm-4.1.7.RELEASE
      - spring-orm-4.2.4.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-tx-4.1.7.RELEASE
      - spring-tx-4.2.4.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-web-4.1.7.RELEASE
      - spring-web-4.2.4.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-webmvc-4.1.7.RELEASE
      - spring-webmvc-4.2.4.RELEASE
      - \*
      - \*
      - \*
    * - Spring Data Commons
      - spring-data-commons-1.9.3.RELEASE
      - spring-data-commons-1.11.1.RELEASE
      - \*
      - \*
      - \*
    * - Spring Security
      - spring-security-acl-3.2.7.RELEASE
      - spring-security-acl-4.0.3.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-security-config-3.2.7.RELEASE
      - spring-security-config-4.0.3.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-security-core-3.2.7.RELEASE
      - spring-security-core-4.0.3.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-security-taglibs-3.2.7.RELEASE
      - spring-security-taglibs-4.0.3.RELEASE
      - \*
      - \*
      - \*
    * -
      - spring-security-web-3.2.7.RELEASE
      - spring-security-web-4.0.3.RELEASE
      - \*
      - \*
      - \*
    * - Spring Data JPA
      - spring-data-jpa-1.7.3.RELEASE
      - spring-data-jpa-1.9.1.RELEASE
      -
      -
      - \*
    * - Hibernate Validator
      - hibernate-validator-5.1.3.Final
      - hibernate-validator-5.2.2.Final
      -
      -
      - \*
    * -
      - hibernate-entitymanager-4.3.10.Final
      - hibernate-entitymanager-4.3.11.Final
      -
      -
      - \*
    * - AspectJ
      - aspectjrt-1.8.6
      - aspectjrt-1.8.7
      - \*
      - \*
      - \*
    * -
      - aspectjweaver-1.8.6
      - aspectjweaver-1.8.7
      - \*
      - \*
      - \*
    * - SLF4J
      - jcl-over-slf4j-1.7.12
      - jcl-over-slf4j-1.7.13
      - \*
      - \*
      - \*
    * -
      - slf4j-api-1.7.12
      - slf4j-api-1.7.13
      - \*
      - \*
      - \*
    * - Jackson
      - jackson-annotations-2.4.6
      - jackson-annotations-2.6.4
      - \*
      - \*
      - \*
    * -
      - jackson-core-2.4.6
      - jackson-core-2.6.4
      - \*
      - \*
      - \*
    * -
      - jackson-databind-2.4.6
      - jackson-databind-2.6.4
      - \*
      - \*
      - \*
    * -
      - jackson-datatype-joda-2.4.6
      - jackson-datatype-joda-2.6.4
      - \*
      - \*
      - \*
    * - Jboss Logging
      - jboss-logging-3.1.3.Final
      - jboss-logging-3.3.0.Final
      - \*
      - \*
      - \*
    * - Joda Time
      - joda-time-2.5
      - joda-time-2.8.2
      - \*
      - \*
      - \*
    * - Apache Commons Dbcp2
      - commons-dbcp2-2.0.1
      - commons-dbcp2-2.1.1
      - \*
      - \*
      - \*
    * - Apache Commons Pool2
      - commons-pool2-2.2
      - commons-pool2-2.4.2
      - \*
      - \*
      - \*
    * - Apache Commons Collections
      - commons-collections-3.2.1
      - commons-collections-3.2.2
      - \*
      - \*
      - \*


