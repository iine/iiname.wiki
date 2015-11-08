# Vagrantの設定

## Vagrantファイルの変更

 下記の設定をVagrantfileに追加する。
 似たような行がコメントなっていたりするので、探して変更する。ないときは追加。

 1. ポートホワーディングの設定

    ```
    config.vm.network :forwarded_port, guest: 22, host: 2222, id: "ssh", auto_correct: true
    config.vm.network "forwarded_port", guest: 3000, host: 3000
    config.vm.network "forwarded_port", guest: 4567, host: 4567
    ```

 2. ホストオンリーアダプターの追加 (nfsマウントはこのアダプター経由で通信する)
    
    ```
    config.vm.network "private_network", ip: "192.168.33.10"
    ```

 3. 同期フォルダーの設定

    ```
    config.vm.synced_folder ".", "/vagrant", :nfs => true
    config.vm.boot_timeout = 600
    ```

## ホストマシンでNFSの設定
 Windows7 Home Editionの場合は別途、nfsサーバのソフトが必要

----
## 参考文献

* 前提知識的な記事

 VirtualBox上のUbuntuでNAT+ホストオンリーネットワーク構成にするメモ　　
 http://qiita.com/hnw/items/77be84138f5ec48353da

 これは前提知識として知っておくべきこと。実際にはvagrantが自動でやってくれるので必要ない 
 が、vagrantの自動実行がうまくいかない場合に確認する必要がある。

* syncedフォルダの設定

 Vagrant + VirtualBox で nfs を使って、synced_folder を速くする  
 http://www.1x1.jp/blog/2013/08/vagrant_synced_folder_with_nfs.html

* パスワード聞いてこなくするためのsudoersファイルの設定

 VagrantでNFSを使うときのsudoパスワード入力を省略する方法  
 http://issei-m.hatenablog.jp/entry/2013/11/06/131242

 メモ：Vagrant の NFS synced folder でいちいちパスワード聞いてこなくするやつ   
 http://qiita.com/yungsang/items/68f0ac35cd2774b3b957

* NFSの設定
 Vagrantのshare folderが遅い時はNFSを使うといいです   
 http://qiita.com/itopan88/items/06d7c7a08f2d681b042a