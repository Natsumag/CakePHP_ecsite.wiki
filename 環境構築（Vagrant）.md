# 
1. VirtualBox・Vagrantのインストール
* VirtualBox: https://www.virtualbox.org/wiki/Downloads
* Vagrant: https://www.vagrantup.com/downloads.html
2. boxファイルの登録
`vagrant box add {VM名} {boxファイルダウンロードURL}`
* 今回登録したboxファイル:CentOS 7.2 x64 (Minimal, Puppet 4.2.3, Guest Additions 4.3.30)
* https://github.com/CommanderK5/packer-centos-template/releases/download/0.7.2/vagrant-centos-7.2.box
3. Vagrantfileの作成・設定
* 作成: `vagrant init {VM名}`
* 設定: `vim Vagrantfile` でVagrantfileに以下の情報を追記・コメントアウト
* `config.vm.provision :shell, :path => "provision.sh" //provision.shファイルの設定`
* `config.vm.network "private_network", ip: "192.168.33.10" //VMのIPアドレスの設定`
* `config.vm.synced_folder "./", "/vagrant", :mount_options => ["dmode=777", "fmode=777"] //パーミッションの設定`
4. provision.shファイルの作成（PHP,MySQL,composer,Apche,共有フォルダの設定）
* [provision.sh.zip](https://github.com/Natsumag/CakePHP_ecsite/files/6289255/provision.sh.zip)
5. Vagrantの起動とssh接続
* 起動: `vagrant up`
* ssh接続: `vagrant ssh`
6. CakePHPインストール
* `composer create-project --prefer-dist cakephp/app:^3.9 {アプリ名}`