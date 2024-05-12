# MacBookでFFMを使用する

The date this article was written : 2021/08/12

waveファイルをmp3に変換したくて、FFmpegをMacbookにインストールしました。  
そのときのメモです。

## 🔹 前提

[Homebrew](https://brew.sh/index_ja) がインストールされていること。

## 🔹 手順

- **FFmpegをインストールする**
    - ターミナルを開き、次のコマンドを入力してEnterキーを押下
        
        ```
        brew install ffmpeg
        ```
        
- **FFmpegをアップデートする**
    - ターミナルを開き、次のコマンドを入力してEnterキーを押下
        
        ```
        brew update ffmpeg
        ```
        
- **FFmpegをアンインストールする**
    - ターミナルを開き、次のコマンドを入力してEnterキーを押下
        
        ```
        brew uninstall ffmpeg
        ```
        
- **WAV → MP3 変換**
    - ターミナルを開き、次のコマンドを入力してEnterキーを押下
        
        ```
        ffmpeg -i input.wav output.mp3
        ```
        

サンプルレートやチャンネル数指定などのオプションは、[FFmpeg](https://www.ffmpeg.org/)の公式サイトで確認。
