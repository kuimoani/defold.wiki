# Workflow
이 매뉴얼은 Defold에서 어떻게 에셋을 다루는지, 어떻게 강력한 리펙토링을 사용하여 당신의 프로젝트 구조를 쉽게 바꾸는지, 그리고 협업 방법 및 외부 에디터나 기본 Git 도구같은 고급 주제를 안내합니다.

## Assets
게임 프로젝트는 일반적으로 다양하고 전문적인 생산 프로그램으로 제작되는 그래픽, 3D모델, 사운드, 애니메이션 등 많은 수의 외부 에셋으로 구성되어 있습니다. Defold는 기본적으로 외부 툴로 별도 작업을 하고, 작업중인 파일을 저장하고, Defold로 에셋을 임포트하여 프로젝트 파일을 구조화 하는 것으로 마무리하는 작업흐름으로 셋팅되어 있습니다.

Git은 주로 소스코드나 텍스트 파일을 처리하도록 개발되었으며 이들 파일은 매우 적은 용량으로 저장할 수 있습니다. 각 버전 간의 변경사항만 저장되므로 프로젝트의 모든 파일들의 광범위한 변경 히스토리를 비교적 적은 비용으로 유지할 수 있습니다. 다만 이미지나 사운드 같은 바이너리 파일은 Git의 저장방식은 도움이 되지 않습니다. 체크인하고 동기화하는 각각의 새 버전은 거의 같은 공간을 차지합니다. 이는 일반적으로 최종 프로젝트 에셋(JPEG, PNG 이미지나 OGG같은 사운드 파일 등등)에는 중요한 이슈는 아니지만 작업중인 프로젝트 파일(PSD나 Protools 프로젝트 등등)엔 문제가 될 수도 있습니다. 이들 프로젝트나 파일의 타입은 목표로 하는 에셋보다 고해상도로 작업하는 것이 일반적이므로 용량이 매우 커질 수 있습니다.

일반적으로 Git에 대규모 작업파일을 올리는 것을 피하고 대신 백업을 유지하고 별도의 솔루션을 사용하는 것이 가장 좋은 방법입니다. 만약 큰 스케일의 에셋 파일 생성이 필요한 경우에는 간단한 스크립트를 짜서 최종 파일만 Defold 프로젝트 계층 폴더로 복사하는 방법이 일반적입니다.

## Refactoring
리펙토링은 설계를 개선하기 위하여 이미 개발된 코드나 에셋을 재구성하는 프로세스를 말합니다. 프로젝트를 개발하는 과정에서는 뭔가를 바꾸거나 옮겨야 할 일이 종종 발생하곤 합니다:

- 네이밍 컨벤션이나 명확성을 위해 이름을 변경할 필요가 있다.
- 프로젝트 계층구조에서 보다 논리적인 구조를 위해 코드나 에셋파일을 이동시킬 필요가 있다.
- 더 나은 기능을 갖춘 새 코드나 에셋이 삭제된 기존 것들을 대체할 필요가 있다.

Defold는 에셋이 사용되는 방식을 추적하여 효과적으로 리펙토링하고 에셋이 이동되거나 이름이 바뀔 경우 자동적으로 참조를 업데이트합니다. 개발자는 그냥 자유롭게 작업하면 되며 이 프로젝트는 파일이 조각나거나 붕괴되는 것을 두려워할 필요가 없는 유연한 구조로 되어 있습니다. Defold는 가능한 쉽게 리펙토링 작업을 할 수 있게 도움이 될 것입니다.

리펙토링 작업 동안에는 Defold는 자동적으로 참조를 업데이트 하지 않을 수도 있습니다.  이 경우에는 에디터가 이 문제를 해결 할 수 없지만 대신 유용한 에러신호를 제공할 것입니다.

예를 들어, Tilemap 컴포넌트를 게임 오브젝트에 추가하고나서 다시 이 컴포넌트 파일을 삭제하면, 게임 실행시 Defold 컴파일러는 에러를 발생할 것입니다. 이때 에디터는 프로젝트뷰, 게임오브젝트 또는 컬렉션 계층에서 모든 관련된 에러를 아이콘으로 표시하므로 해당 문제의 위치를 빠르게 찾는데 도움이 됩니다.

![Error propagation](http://www.defold.com/static/images/workflow/workflow_error_propagation.png)

에러중에 일부는 당신이 에셋을 열어 수정했을 때 Defold가 즉시 에러항목을 표시되기도 하지만, 프로젝트뷰의 에러마크는 컴파일러가 실행될때에만 표시됩니다.

만약 외부 에디터(OS X의 Finder나 Windows의 Explorer나 Shell같은)로 파일의 이름을 바꾸거나 이동시킨다면 자동 리펙토링 메커니즘은 동작하지 않을 것입니다. Defold 에디터 외부에서 파일 작업을 한다면 에셋과 연결된 참조가 깨질 수도 있다는 것에 주의 바랍니다.

## Collaboration
Defold is built on a foundation intended for intense collaboration. Multiple team members can work in parallel on the same content with very little friction. Defold is built upon Git that is designed for distributed collaborative work. Git is an extremely powerful tool that allows for a wide range of workflows and Defold uses it to provide simple and powerful functionality.

When you start working on a project for the first time (by selecting **File > Open Project**), Defold will ask you to create a new local branch for the project.

![New branch](http://www.defold.com/static/images/workflow/workflow_new_branch.png)

Click **New branch** and name the branch. Defold then creates a complete local clone of the project structure, as it exists on the project server. The branches that you create only exist on your computer. You can have as many or as few of them as you like, and you can create new ones and delete old ones at will.

When you start working and save changes you made to the project, these changes will be stored inside the current branch. No one else sees them until you Synchronize your branch with the server repository.

#### Synchronizing

Synchronizing your project branch means that it is brought in sync with the project as it looks on the master branch on the server. Whatever changes that has been made on the server are pulled to your branch and whatever changes that you have made to your local branch are pushed to the server repository.

When you have done some work in your current branch that you wish to share with the rest of the project team, you select **File > Synchronize**. This brings up a window where you can inspect your changes and write a useful commit message:

![Commit changes](http://www.defold.com/static/images/workflow/workflow_commit.png)

All files that are either changed, added or deleted from the project are listed in the top pane of the window. Each file carry an annotation:

** [M] **
The file has been modified in your branch.
** [A] **
The file has been added to your branch.
** [D] **
The file has been deleted from your branch.

To inspect the changes that has been done to a file, simply double click the file in the commit-list to open the Compare window:

![Compare changes](http://www.defold.com/static/images/workflow/workflow_compare_script.png)

The window shows two versions of the file (in case of a modified file. Added or deleted files view differently). On the left hand side is the file as it looked on the server when you last synchronized. The right hand side shows your local version. Any differences are clearly highlighted so you can quickly review them.

The built in file comparison tool works on text files only. However, since Defold stores all working files (game objects, collections, atlases etc etc) in easily understandable JSON files, you can often figure out the meaning of the changes that has been made to such files:

![Compare Gameobject](http://www.defold.com/static/images/workflow/workflow_compare_gameobject.png)


#### Resolving conflicts
If you are working in a team, chances are that another branch have been synchronized to the server repository while you were working on your branch. Some other team member (or yourself for that matter, but on a different branch) might have previously pushed changes to the very files you are about to push to the server.

This is often not a problem and most such conflicts can be automatically resolved. However, if your changes are done in the exact same positions in the working files as the changes on the server, Defold will signal a warning and ask for your help to resolve the conflict.

![Resolve Conflict](http://www.defold.com/static/images/workflow/workflow_resolve_conflict.png)

Select whether you want to keep your version (select "Yours") or the version on the server (select "Theirs"). To view the conflicts, double click the file to open a compare window where the conflicts are highlighted:

![Compare conflicting files](http://www.defold.com/static/images/workflow/workflow_compare.png)

> The editor does not allow you to pick changes from the two conflicting files. If you need to do this you can perform the Git operations from the command line and use a separate merge tool.

External editors and tools

Defold does not provide editing tools for drawing images, creating sound files or bone animation. Such assets need to be created outside of Defold in specialized tools. Defold is agnostic when it comes to what tools it prefers. Any image program that can produce PNG files will do, any sound program that can save WAV files will do and any program that can save or export Spine JSON files will do (refer to the Spine documentation for details).

Defold automatically detects changes to any assets that are in the project hierarchy and updates the editor view accordingly. The update cycle is not instant so you might have to wait a second or two to see your changes in the editor.

The automatic asset tracking allows you to customize your work flow according to your needs.

Shell scripts / batch files
You can use external scripts to automatically rebuild assets. For instance, if your source material are of higher resolution or in a different format you can run a script or batch file that resizes or converts the files before copying them into the proper place in the project hierarchy.
Data generation
You can use custom tools to create specialized data and write it into Lua script files (as table structures)
Opening assets in the text editor

Defold automatically choses the appropriate editor for the item you are trying to edit. However, it is also possible to open any project file in the Defold text editor. In some situations this possibility is extremely useful and it is advisable to, at least, familiarize yourself with the file formats which helps when resolving conflicts.

To open a file in the text editor, right-click the file in the Project view and select Open With > Text Editor:

Open with Text Editor
Note that Defold remembers the choice of editor for the particular file. If you open a file with the Text Editor, subsequent double clicks on the file in the Project view will automatically open the file in the Text Editor. To reset the selected editor for the file, simply right-click the file and select Open With > [Filetype Editor] where [Filetype Editor] is the type of editor used for the file type (e.g. Scene Editor for Game Objects, Tile Source Editor for Tile Sources and so forth)

Extra care should be taken when working with files through the Text Editor. Easy to make errors can prevent the file from being possible to open in the designated editor. For instance, suppose you edit a Game Object file and omits an end-quote character in one of the names:

Missing Quote
If you save this file from the Text Editor and then try to open it in the Scene Editor, Defold will signal an error and you will have to manually fix the error (either by re-editing the file, or by reverting your changes):

Missing Quote
Defold tries to provide helpful error messages and it is often easy to track down the error. If you need further aid, double-click the file in the Changed Files pane to bring up a window with all changes since your last Synchronize.

Git

Defold uses Git to do version tracking on all files in a simple and easily understandable manner.

Each branch you create in the editor is a clone of the remote project repository, stored in a separate folder.
Any changes you do locally are saved in the cloned repository.
When you Synchronize your project, the following happens:
Your changes are committed to the local repository.
The editor pulls any changes from the remote repository and merges it with your local repository.
If there are merge conflicts, you are asked to resolve them.
Finally, your changes are pushed to the remote repo.
The Git command line tool can be used to perform manual operations that the editor does not support. For instance, you can inspect the commit history of the repository:

git log
and then do a checkout from a specific commit:

git checkout <commit hash> <file path>
You can also set up a more advanced work flow if you want, allowing you to pull changes directly between team members. If you run into situations where more than one person work on an experimental branch, you might want to consider utilizing Git for that. Please visit http://git-scm.com to learn more about Git.

Line endings and Windows

When you edit a text file on your computer and press Return on your keyboard, an invisible character sequence is inserted into the file indicating the line ending. Different operating systems use different sequences for historical reasons. These are the most common:

Unix and Mac OS X
A single Line Feed character. (LF, "\n", 0x0A or 10 in decimal)
Windows
One Carriage Return character followed by a Line Feed character (CR+LF, "\r\n", 0x0D0A)
Mac OS 9 (and earlier)
A single Carriage Return character (CR, "\r", 0x0D or 13 in decimal)
You can read more on line endings, or "newlines" at http://en.wikipedia.org/wiki/Newline
When you work together in a team with mixed operating systems, the line endings may cause problems. New files created in the Project View in Defold will get Unix line endings so as long as you work with text files solely within Defold, you should never have any problems. However, external tools that write files with other line endings might cause unexpected problems.

Suppose a team member works on a Windows machine and edits a Lua script file in an external editor that saves files with Windows line endings. She then opens the file in the Defold Lua Editor. Everything looks normal so she synchronizes the changes to the server repository.

Meanwhile, a second team member who works on a Mac OS X machine does some editing in the same file. The changes done by the two team members are in different parts of the script file so normally, Git should automatically resolve the conflict and merge the two sets of changes. Nevertheless, when team member two synchronizes Defold detects a conflict. Team member number two double clicks the file to compare versions and sees that a conflict is highlighted on every single line through the file:

Line endings conflict
What happened is that the two files actually differs in how they encode the line endings. Since one file uses the LF character at the end of each line and the other the characters CR+LF, there is a legitimate conflict on each line and you will have to resolve it. If you have team members that work a lot with external tools line endings will cause merge conflicts all the time.

Line endings in Defold

Defold has some built in tools for seeing and changing line endings. You can turn on visible whitespace in the preferences (select File > Preferences…​):

Configure show whitespace
This setting makes the editor deliberately show all whitespace characters like LF, CR, Space and Tab:

Visible whitespace
There is also a menu option File > Convert Line Delimiters To > …​ where you can select which type of delimiter you want to set for the currently open file.

Make Git deal with line endings properly

Git can be configured to specifically deal with line endings in a number of different ways:

$ git config --global core.autocrlf input
# Configure Git on OS X to properly handle line endings
The global Git setting core.autocrlf takes one parameter:

false
The default. The result is that Git doesn’t touch the line endings of your files. You can check in files with LF, CR+LF line endings, or a mix and Git does not care. If you work in a mixed operating system environment you should not use this setting.
true
Git will process all text files and turn all LF line endings to CR+LF when writing them into the working directory and back to LF when they are checked into the repository again. This is a good setting on Windows machines.
input
Git will process all files and turn all CR+LF into LF line endings when checking files into the repository. When checking files out, the files are untouched. This is a good setting on Unix and OS X machines.
You can configure Git with more fine grained control on how it should deal with line endings by creating a ".gitattributes" file in your repository:

# Set default behaviour, in case users don't have core.autocrlf set.
* text=auto

# Explicitly declare text files we want to always be normalized and converted
# to native line endings on checkout.
*.c text
*.h text
*.sh eol=lf
*.lua text
*.py text
*.script text
*.gui_script text
*.go text

# Denote all files that are truly binary and should not be modified.
*.png binary
*.jpg binary
*.apk binary
*.ipa binary
*.jar binary
*.zip binary
*.ogg binary
See the Git documentation on ".gitattributes" at http://git-scm.com/docs/gitattributes for details.