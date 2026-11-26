brew 'bat'
brew 'bitwarden-cli'
brew 'chezmoi'
brew 'eza'
brew 'ffmpeg' # media
brew 'gh'
brew 'fnm' # dev
brew 'helix'
brew 'libavif'  # media
brew 'maven' # dev
brew 'openjdk' # dev
brew 'pnpm' # dev
brew 'openai-whisper'
brew 'pandoc' # docs, AI
brew 'poppler' # docs, AI
brew 'ripgrep'
brew 'StanMarek/tap/ghost-complete', trusted: true
brew 'starship'
brew 'typst'  # docs, AI
brew 'uv' # dev
brew 'yt-dlp'

cask 'adguard'
cask 'android-file-transfer'
cask 'anydesk'
cask 'bitwarden'
cask 'calibre'
cask 'chatgpt' # AI
cask 'clearvpn'
cask 'claude' # AI
cask 'claude-code@latest' # AI
cask 'codex' # AI
cask 'docker-desktop' # dev
cask 'firefox' # dev
cask 'font-maple-mono-nf'
cask 'google-gemini' # AI
cask 'google-chrome'
cask 'iterm2'
cask 'jetbrains-toolbox' # adds shell scripts
cask 'keka'
cask 'libreoffice' # docs, AI
cask 'megasync'
cask 'microsoft-teams' # work
cask 'muse-code' # AI
cask 'obs'
cask 'obsidian'
cask 'raycast'
cask 'readdle-spark'
cask 'tailscale-app'
cask 'telegram'
cask 'ticktick'
cask 'vlc'
cask 'vorssaint'
cask 'zoom' # work

# Opt in with HOMEBREW_DISTRACTIONS_HOME=/ (global) or a user's home directory.
distractions_home = ENV['HOMEBREW_DISTRACTIONS_HOME']
if distractions_home && !distractions_home.empty?
  brew 'lc0' # gaming
  brew 'stockfish' # gaming

  cask 'battle-net' # gaming; choose the destination in its interactive installer
  cask 'crossover', args: { appdir: "#{distractions_home}/Applications" } # gaming
  cask 'discord', args: { appdir: "#{distractions_home}/Applications" }
  cask 'steam', args: { appdir: "#{distractions_home}/Applications" } # gaming
  cask 'thedavidweng/unsigned-tap/qbittorrent', trusted: true, args: { appdir: "#{distractions_home}/Applications" }
  cask 'whatsapp', args: { appdir: "#{distractions_home}/Applications" }
end
