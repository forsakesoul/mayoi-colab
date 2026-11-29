# mayoi-colab

English · [简体中文](README.zh-CN.md)

Preview Jupyter notebooks in Mayoi and run individual code cells on an existing Google Colab runtime under your own Google account.

## Installation

```sh
mayoi plugin install forsakesoul/mayoi-colab
```

You can also enter `forsakesoul/mayoi-colab` in **Plugins → Manage Plugins…**. Enable **Google Colab** after installation. Tested with Mayoi 0.23.6 on macOS and Google Colab CLI 0.8.0.

## Usage

1. Open a local folder and a version 4 `.ipynb` notebook in Mayoi. Press **⇧⌘V** to switch between JSON source and the cell preview. The preview works offline.
2. To connect to Colab, install the official CLI (for example, `uv tool install google-colab-cli==0.8.0`) and run `colab usage` in a terminal to sign in. If Mayoi cannot find the CLI, set the plugin’s `path` to the absolute path printed by `command -v colab`. The CLI manages sign-in and stores runtime credentials locally.
3. Press **⇧⌘P** and search for **Colab**. Use **Connect to a Colab Session** to select an existing named CLI session. Then choose **Run Notebook Cell on Colab** and pick a cell. Browser sessions listed as `[?]` cannot be attached through the CLI. Starting a new runtime consumes compute according to your account plan.
4. **Read Colab Job Log** shows the last 8 KiB of a remote file. Run it again to refresh. **Show Colab Compute Units** displays your balance and usage rate. **Download File from Colab** takes a full runtime path such as `/content/output.png` and saves each download in a separate folder under the local workspace.

Mayoi 0.23.6 opens notebooks as JSON source by default. When working across multiple project windows, finish each command in the window where you started it. Some workspace and prompt APIs in this version use the frontmost window. Remote commands require the official CLI on macOS or Linux. Reading logs also requires OpenSSH. Live testing on an NVIDIA L4 covered CUDA execution, a cell that raised an exception, log reads, and file downloads.

[Google Colab CLI](https://github.com/googlecolab/google-colab-cli) · [Mayoi](https://github.com/sorrycc/Mayoi)
