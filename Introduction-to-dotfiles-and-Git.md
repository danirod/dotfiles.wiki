## What are dotfiles?

Dotfiles are little hidden files used on UNIX-based systems such as Linux,
BSD or MacOS X to store user settings. They usually start with a dot, and
they are not usually listed by tools and file managers. Unlike the more
database-centric style that the Microsoft Windows registry uses for storing
user settings, these settings are plain files, that are easy to understand
and modify.

## What is this repository?

This Git repository contains a copy of my dotfiles. This repository doesn't
contain the entire configuration of my computer, but it has the configuration
for the most basic applications that I use daily such as Zsh or Tmux.

Basically, cloning this repository and installing the dotfiles for an
application at the location that application expects the dotfiles to be,
will make the application behave like I expect to on one of my machines.
Why? Just keep reading the following sections.

## Why tracking dotfiles in Git

Git is a very powerful distributed control version system that makes it easy
to manage versions of particular files in a folder. Git can be used to track
changes done to a software project, a book draft or almost anything. You can
track changes, rollback to a previous version, and using branches and merges
you can have several different versions in parallel.

Tracking your dotfiles has a few benefits:

* Local versioning: you can keep snapshots of your configuration. Say you
  change something that turns out not to be a very smart change. You can
  rollback using Git to a previous version.
* Multiple settings: you can keep multiple settings in parallel via
  branches, which is cool if you want to host multiple "profiles" (different
  settings for work and non-work, custom settings for a particular project...)
* Cloud backup: using remotes you can push your repository to a different
  location, such as GitHub, like I do. Keeping an online backup of my
  configuration is good if my OS ever crashed and I had to reinstall. Plus,
  I can setup my configuration on a new machine, physical or virtual, with
  just a clone.
* Synchronization: talking about multiple computers, how about keeping the
  configuration the same on all of them. Via remotes you can pull your latest
  changes you did on a different machine to make both machines host the
  same settings.

## Recommended approach

The most common approach is to keep your configuration files centralized in a
folder, maybe ~/.dotfiles or ~/dotfiles. Then, symlink your files from your
dotfiles directory to the place where they should be in. As an example,
~/.bashrc could be a symlink pointing to ~/.dotfiles/bash/bashrc. The point of
this is that any modification to your ~/.bashrc will automatically modify the
central copy.

This approach is only valid when your operating system supports symlinks on a
easy fashion. Therefore, you need an OS that supports this, such as Linux,
BSD or MacOS X. Since these are the operating systems that use dotfiles,
you shouldn't need to worry. But if you try to use your dotfiles on Windows
(Cygwin, MSYS or similar), you'll have to use workarounds.