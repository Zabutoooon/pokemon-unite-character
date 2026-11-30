UNITE BUILD LAB - 初期セットアップ

【内容】
- index.html : ポケモン一覧、検索、キャラクター詳細、簡易育成診断、編集者画面
- supabase.sql : データテーブルと閲覧/編集権限の設定

【公開前のセットアップ】
1. Supabaseで新しいプロジェクトを作成します。
2. Authenticationで編集者用アカウントを1つ作成します。公開サインアップは必要に応じて無効化してください。
3. SQL Editorでsupabase.sqlを実行します。
4. Authentication > Usersで編集者のUIDをコピーします。
5. SQL内の REPLACE_WITH_EDITOR_AUTH_USER_UUID をそのUIDに置き換えて、関数 public.is_site_editor を再作成します。
   例：select (select auth.uid())::text = 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx';
6. index.htmlの SUPABASE_URL と SUPABASE_ANON_KEY にプロジェクトURLとpublishable/anonキーを設定します。
   service_role keyは絶対にHTMLへ書かないでください。
7. index.htmlを静的ホスティング（GitHub Pages、Netlify等）に配置します。ローカルで試す場合もHTTPサーバーで開くことを推奨します。

【権限】
- 未ログイン閲覧者：SELECTのみ
- ログインした一般ユーザー：SELECTのみ（編集RLSで拒否）
- 指定したUIDの編集者：追加・更新・削除可能
- UIの表示制御だけでなく、SupabaseのRLSで制限しています。

【注意】
- これはサイトの基盤・雛形です。サンプルのキャラクター情報は説明用で、現行環境の正確な推奨構成ではありません。
- 公式の画像・ロゴ・ゲーム内データを掲載する場合は、利用条件を確認してください。
- ポケモンユナイトの仕様や環境は更新されるため、編集者が情報を定期更新してください。
- データの削除や編集を実運用する前に、Supabaseのバックアップを設定してください。
