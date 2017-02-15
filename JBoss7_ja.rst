JBoss EAPを利用する際の注意点
********************************************************************************

.. list-table:: 確認環境のバージョン情報
    :widths: 12 12 12 14 12 12 14 12
    :header-rows: 1

    * - terasoluan-gfw
      - OS
      - Java
      - JBoss
      - RDBMS
      - Browser
      - Mail Server
      - Message Queue
    * - 5.3.0.RELEASE
      - CentOS 7.2
      - OpenJDK 8u111
      - JBoss EAP 7.0.0
      - PostgreSQL 9.6.1
      - Firefox ESR 38 (38.5.0)
      - Postfix 2.10.1 + Dovecot 2.1.10
      - ActiveMQ 5.13.4

はじめに
====================================================================================================================

JBoss EAP(JBoss Enterprise Application Platform)7.0環境においてTERASOLUNA Server Framework for Java (5.x)を使用する場合、
以下の設定が必要となる。

* \ ``jboss-deployment-structure.xml``\ の作成と設定
* URIエンコーディングの設定
* ファイルアップロードの設定

