Catalina refuses to run unsigned binaries by default, which affects workflows written in languages like Go or Swift.

I am aware of two possible solutions (though can't confirm either, as I have no intention of installing Catalina until it's fixed).


## All workflows at once

@baa76 [suggests that adding Alfred to "Developer Tools" will stop Catalina griping about unsigned binaries](https://github.com/deanishe/alfred-sublime-text/issues/20#issuecomment-549022775):

![](https://camo.githubusercontent.com/b55fc11fea93412751925c0bf23d4d8fabeade6d/68747470733a2f2f636f6e74656e742e696e766973696f6e6369632e636f6d2f723232393439312f6d6f6e74686c795f323031395f31312f696d6167652e706e672e34336561656162616332326136376461626234386439366534313961393431612e706e67 "")


## Individual workflows

Apparently the "right-click and open" method for unsigned applications also works with binaries:

1. Right-click on the workflow in Alfred Preferences and choose "Open in Finder"  
   ![Workflow context menu in Alfred Preferences](https://raw.githubusercontent.com/deanishe/awgo/master/images/alfred-preferences.png)
2. In Finder, right-click on the binary and choose "Open":  
   ![Finder context menu with Open selected](https://raw.githubusercontent.com/deanishe/awgo/master/images/open-popup.png)
3. Allow the workflow binary to run in the resulting dialog

Note: Finder will probably try to run the binary in Terminal.app and it will throw an error. This is expected.


### Alternative method


@jefftriplett posted [a solution here](https://github.com/deanishe/alfred-sublime-text/issues/20#issuecomment-539578934):

1. System Preferences >> Security & Privacy >> General
2. Click the :lock: to allow changes
3. Then check out the Allow apps downloaded from: [x] App Store and identified developers
4. Restart Alfred
5. Try the workflow again
6. Back out of Security & Privacy
7. Re-enter Security & Privacy
8. There should now be an Allow `<binary-name>` option which you'll want to allow
9. Restart Alfred again
10. Try the workflow again and repeat the steps 6+ as needed. 
