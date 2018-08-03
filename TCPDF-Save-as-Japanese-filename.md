> <?php

> /**
>  * test.php
>  *
>  * @since 2016/07/26
>  */
> // エラー表示
> ini_set('display_errors', 1);
> error_reporting(E_ALL);

> require_once 'tcpdf/tcpdf.php';

> $pdf = new TCPDF();

> $name = '日本語.pdf';

> // ファイル名をマルチバイトに設定すると、TCPDFがファイル名を強制的に置き換えてしまう。
> // @see http://www.tailtension.com/cakephp/510/
> $string = $pdf->Output($name, 'S');

> // browscap を利用する
> // @see http://php.net/manual/ja/function.get-browser.php
> // browscap.ini が存在しないときは、取得する
> if (empty(ini_get('browscap'))) {
>     if (!file_exists('browscap.ini')) {
>         $url = 'https://browscap.org/stream?q=Lite_PHP_BrowsCapINI';
>         $contents = file_get_contents($url);
>         file_put_contents('browscap.ini', $contents);
>     }
>     ini_set('browscap', 'browscap.ini');
> }
> $browser = get_browser();

> // クライアントがWindowsの時はファイル名を SJIS-WIN に変換する
> if (preg_match("/win/i", $browser->platform)) {
>     $name = mb_convert_encoding($name, 'SJIS-WIN', 'UTF-8');
> }

> header("Pragma: public");
> header("Expires: 0");
> header("Cache-Control: must-revalidate, post-check=0, pre-check=0");
> header("Content-Transfer-Encoding: binary ");
> header('Content-Type: application/octet-streams');
> header("Content-Disposition: attachment; filename=\"{$name}\"");
> echo $string;
> exit;

source : https://teratail.com/questions/42269