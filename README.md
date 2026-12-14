# ![Mapping the design space](docs/map.png)

Say I'm working on a text editor and I'd like to be able to undo changes after I've closed the file.

If I ask an agent how to go about it, I might get a fairly detailed comparison of Git and SQLite. I still haven't decided what I mean by undo.

## What does undo actually do?

| Decision | A few possibilities |
| --- | --- |
| What gets saved? | Every edit, each save, or a checkpoint I create |
| What can I restore? | A selection, a file, or the entire project |
| Where does the history live? | Beside the file, in the editor, or in a repository |
| What happens if I edit an older version? | Keep both versions or replace the newer one |

I can use Git to store a snapshot of the entire project and still give someone the option to restore a single file.

This is the sort of thing I'd like to work through before an agent starts implementing one of the options.

## Try it

> I’ve already decided that undo needs to survive closing the file. Look at how the editor currently saves a document. Which decisions can we make independently? Ask me the first question that would change the implementation.

[Read the skill](SKILL.md) · [Workflow](SKILL.md#workflow)

## Use the skill

Open [SKILL.md](SKILL.md) to read the instructions. To install it in a project that supports the Agent Skills format, run this from the project root.

```sh
mkdir -p .agents/skills
git clone https://github.com/jeremysball/mapping-design-space.git .agents/skills/mapping-design-space
```

[MIT license](LICENSE.md)
