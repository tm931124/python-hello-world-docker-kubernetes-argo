# FastAPI Hello World

Docker、Kubernetes、Argo CD、GitLab CI を段階的に学ぶための、最小構成の
FastAPI アプリです。

`http://127.0.0.1:8000/` にアクセスすると、`"Hello World"` を返します。

## 環境

- Windows 11
- Git Bash
- Python 3.12 以降
- Docker Desktop（Dockerで動かす場合）

## Pythonの確認

Git Bashを開き、Pythonが使用できるか確認します。

```bash
python --version
```

バージョンが表示されない場合はPythonをインストールしてください。インストール時は
PythonをPATHへ追加するオプションを有効にし、完了後にGit Bashを開き直します。

## ローカルで起動する

プロジェクトのフォルダをGit Bashで開き、次のコマンドを実行します。

```bash
python -m venv .venv
source .venv/Scripts/activate
python -m pip install --upgrade pip
python -m pip install -r backend/requirements.txt
uvicorn backend.main:app --reload
```

仮想環境が有効になると、プロンプトの先頭に `(.venv)` と表示されます。

ブラウザで <http://127.0.0.1:8000/> を開くか、別のGit Bashで確認します。

```bash
curl http://127.0.0.1:8000/
```

期待するレスポンス:

```json
"Hello World"
```

FastAPIが自動生成するAPIドキュメントは
<http://127.0.0.1:8000/docs> で確認できます。

停止するには、起動したGit Bashで `Ctrl+C` を押します。仮想環境を終了するには
次のコマンドを実行します。

```bash
deactivate
```

## Dockerで起動する

Docker Desktopを起動してから、Git Bashで実行します。

```bash
docker build -t fastapi-hello-world ./backend
docker run --rm -p 8000:8000 fastapi-hello-world
```

## Docker Composeで起動する

Docker Desktopを起動してから、プロジェクトのルートディレクトリで実行します。
以前の `docker run` で起動したコンテナが動いている場合は、先に `Ctrl+C` で停止してください。

```bash
docker compose up --build
```

起動後、次のURLにアクセスします。

- フロントエンド: <http://127.0.0.1:3000/>
- FastAPI: <http://127.0.0.1:8000/>
- APIドキュメント: <http://127.0.0.1:8000/docs>

フロントエンドはNginxで配信され、`/api/` へのリクエストをFastAPIの
`backend` サービスへ転送します。

停止するには `Ctrl+C` を押し、コンテナを削除します。

```bash
docker compose down
```

## Kubernetesで起動する

Docker DesktopのKubernetesクラスタを起動してから、ローカルイメージをビルドします。

```bash
docker compose build
```

Docker Desktopのkindノードへ、ビルドしたイメージを読み込ませます。

```bash
docker save hello-backend:local hello-frontend:local |
  docker exec -i desktop-control-plane ctr --namespace=k8s.io images import -
```

マニフェストをクラスタへ適用し、状態を確認します。

```bash
kubectl apply -f k8s/
kubectl get deployments
kubectl get pods
kubectl get services
```

フロントエンドへアクセスするため、別のGit Bashでポートフォワードします。

```bash
kubectl port-forward service/frontend 3000:80
```

<http://127.0.0.1:3000/> を開きます。ポートフォワードの停止は `Ctrl+C` です。

Kubernetes上のアプリを削除するには、次を実行します。

```bash
kubectl delete -f k8s/
```

起動後、<http://127.0.0.1:8000/> にアクセスします。停止するには `Ctrl+C` を
押します。

## ファイル構成

```text
.
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── index.html
│   ├── nginx.conf
│   └── Dockerfile
├── compose.yaml
└── README.md
```

## この後の学習ステップ

1. Dockerイメージをビルドしてコンテナを起動する
2. KubernetesのDeploymentとServiceを作る
3. Argo CDでKubernetesマニフェストを継続的に同期する
4. GitLab CIでテストとDockerイメージのビルドを自動化する
