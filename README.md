<div align="center">

# classlist

[![License](https://img.shields.io/badge/LICENSE-MIT-5C9E31?style=for-the-badge)](LICENSE)
[![Python](https://img.shields.io/badge/PYTHON-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org)
[![Built by](https://img.shields.io/badge/BUILT%20BY-JGALEA-8A2BE2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jgalea)

**Read your school's Classlist account from your computer instead of the app: the parent directory, class groups, posts, events and messages.**

</div>

Classlist is the app a lot of schools use for parent-to-parent messaging, class lists and events. It works fine, but everything lives inside the app, which means scrolling to find the thing you half remember reading. This tool puts the same information in a terminal window, where you can search it, read a whole class group at once, or check what is coming up without opening anything.

It reads, and it can write: post to a group, list something on the Marketplace, comment on a post, reply to an event invitation, and send a private message. Every one of those shows you what is about to be sent and waits for you to confirm.

This is an unofficial tool, not made by or connected to Classlist.

## What you need

A Mac, Linux or Windows computer with Python 3.9 or newer. Macs and most Linux systems already have it. On Windows you install it first, which the steps below cover.

You also need a Classlist account you already log into, with the email and password you normally use. If your school uses a different system, this will not help.

## Installing it

On a Mac or Linux, open the Terminal app. On a Mac, press Command and Space together, type Terminal, and press Enter. A window with a text prompt appears. Copy each block below, paste it in, and press Enter.

First, download the tool:

```
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/jgalea/classlist-cli/main/classlist -o ~/.local/bin/classlist
chmod +x ~/.local/bin/classlist
```

Then let your computer find it:

```
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

That second step is only needed once, ever. On Linux, if your shell is bash, use `~/.bashrc` instead of `~/.zshrc`.

On Windows, open PowerShell from the Start menu and install Python first if you don't have it:

```
winget install Python.Python.3.12
```

Then open a new PowerShell window and paste:

```
mkdir "$HOME\bin" -Force
curl.exe -fsSL https://raw.githubusercontent.com/jgalea/classlist-cli/main/classlist -o "$HOME\bin\classlist.py"
Set-Content "$HOME\bin\classlist.cmd" '@py "%USERPROFILE%\bin\classlist.py" %*'
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path", "User") + ";$HOME\bin", "User")
```

Open one more new PowerShell window so it picks up the PATH change, and `classlist` works from there on. The Windows steps haven't been tested on a real Windows machine yet; if something breaks, open an issue.

## Signing in

```
classlist login
```

It asks for your Classlist email and password. The password is typed blind, so nothing appears as you type it, which is normal. It goes straight to Classlist and is never written to your computer.

Classlist may email you a verification code the first time. Type the code in when asked.

After that you stay signed in. If the session ever expires, the tool asks again by itself. To sign out and delete what is stored, run `classlist logout`.

## Using it

Every command starts with the word `classlist`.

```
classlist pupils
```

Your children and the classes they are in.

```
classlist contacts
classlist contacts smith
classlist contacts --class 2B
```

The parent directory: everyone, or the parents matching a name, or one class. Searching by a child's name works too, which is usually how you actually know people.

```
classlist groups
```

Every group you belong to, with how many unread posts each one has.

```
classlist posts
classlist posts --group 5551234567890123
```

The activity stream, newest first, or just one group. Group ids come from `classlist groups`.

```
classlist events
classlist events --past
```

What is coming up and whether you have replied, or what has already happened.

```
classlist messages
classlist thread 5559876543210987
```

Your conversations, then one conversation in full. Thread ids come from `classlist messages`.

```
classlist listings
classlist listings --days 30
```

What is for sale, wanted or given away in the school Marketplace: the title, the price, who listed it and a line of the description. Defaults to the last three days.

```
classlist sell "Kids' bike, 16 inch" "Outgrown, works well" --price 40 --category BIKES --photo bike.jpg --photo side.jpg
classlist sell "Board games" "Box of six, all complete" --free
```

Lists an item on the school Marketplace with up to 20 photos. Photos are turned upright and resized the way the web app does it (needs Pillow; without it they go up as they are). Categories match the app: `BABY_TODDLER`, `BIKES`, `BOOKS`, `CLOTHES`, `HOME_GARDEN`, `MUSICAL_INSTRUMENTS`, `SPORTS_EQUIPMENT`, `TECHNOLOGY`, `UNIFORM`, `OTHER` (the default).

```
classlist post "Anyone know when the book fair starts?" --group 5551234567890123
```

Writes a post to one of your groups. Group ids come from `classlist groups`.

```
classlist comment 5551234567890123 "Starts at nine, I asked yesterday"
classlist comment 5551234567890123 "Agreed" --reply-to 5559876543210987
```

Comments on a post, or replies to a comment on it. Post ids come from `classlist posts`.

```
classlist rsvp 5551234567890123 going
classlist rsvp 5551234567890123 maybe
classlist rsvp 5551234567890123 no
```

Answers an event invitation. Event ids come from `classlist events`.

```
classlist message "Is the lift still on for Friday?" --to "Jane Smith"
classlist reply 5559876543210987 "Yes, see you at nine"
```

Sends a private message, or replies in a conversation you already have. For a new message, name the person the way the directory spells it, and repeat `--to` for several people. Thread ids come from `classlist messages`.

Each of these prints the message and who is getting it, then waits for you to type `y`. Add `--yes` to skip that, which is what you would do in a script.

```
classlist digest
classlist digest --days 7
classlist digest --group 5551234567890123
```

One summary of everything that happened: school announcements, comments on your own posts, comments on posts you follow, new messages, events coming up with a reminder of the ones you have not answered, new Marketplace listings, and the posts themselves grouped by group. Defaults to the last day and the next week of events. This is the one to run if you only run one.

```
classlist notifications
classlist announcements
classlist classes
```

Recent notifications, school announcements, and the list of classes with their ids.

`classlist posts`, `classlist notifications` and `classlist announcements` take `-n 5` to show fewer items. Any command takes `--json`, on either side of the command name, to print the raw data for a spreadsheet or another program.

## Where your information is kept

Everything lives in a folder called `.config/classlist` inside your home folder. On a Mac or Linux it is readable only by you. On Windows it sits in your user folder, covered by the normal Windows account permissions.

Your password is not stored. What is stored is the session token Classlist hands back when you sign in, which is what keeps you logged in.

A copy of the parent directory is saved there too, so that searching it is instant instead of downloading everyone again. It is refetched once it is more than fifteen minutes old, but the file itself stays on disk until then, and after that until the next command replaces it. It holds names, classes and children's names, the same things the app shows you, and nothing else from the response.

To remove it along with your session:

```
classlist logout
```

## When something does not work

If you see `command not found: classlist` (or "not recognized" on Windows), the PATH step did not take. Close the Terminal or PowerShell window, open a new one, and try again.

If it says it cannot ask for your password, you are not running it in a Terminal or PowerShell window. Run `classlist login` directly rather than from a script.

If a command fails with a number like 401 or 403, your session has expired in a way the tool could not fix. Run `classlist login` again.

## What it cannot do

It cannot attach a photo or a file to anything it sends, create an event, or buy an event ticket.

Two things Classlist's own servers refuse for a parent account, so they are not offered: the full text of a school announcement, and searching the directory on the server. The announcement list still shows the subject, who sent it and when, and `classlist contacts` searches the copy on your own computer instead.

The verification-code step is built from the app's own sign-in flow, but the account it was developed against was never asked for a code, so that path has not been tested against a live prompt.

## Licence

MIT. See [LICENSE](LICENSE).
