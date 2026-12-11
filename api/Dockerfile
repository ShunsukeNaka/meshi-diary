# Cloud Run で動かす API のイメージ。api/ をコンテキストにしてビルドする（docker build api）。
FROM golang:1.25 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
# cgo を使わない静的バイナリにする。gen2brain/webp は既定で libwebp を動的に読み込もうとし、
# そのためにバイナリが動的リンクになる（distroless/static では起動しない）ので、nodynamic で Go に変換した実装だけを使う
RUN CGO_ENABLED=0 go build -tags nodynamic -trimpath -ldflags="-s -w" -o /server ./cmd/server

# CA 証明書（Neon・R2・Google への TLS）と /tmp（写真のアップロードの一時ファイル）がある最小のイメージ
FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /server /server
# Cloud Run は PORT を渡すので、全アドレスで待ち受ける（config.Load）
ENTRYPOINT ["/server"]
