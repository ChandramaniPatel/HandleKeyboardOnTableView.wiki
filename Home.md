# Welcome to the HandleKeyboardOnTableView wiki!

Try this .This is implemented on my working Project . Follow the steps.

**1.Create a Subclass of UITableView and override touches_ended method.**
e.g.:

_class BaseTableView: UITableView {_

_override func touchesEnded(_ touches: Set<UITouch>, with event: UIEvent?) {_

_    super.touchesEnded(touches, with: event)_

_    self.endEditing(true)_

}

}

**2. Drag a tableview on to storyboard's ViewController and attribute inspector change class name to BaseTableView**

**3.Now On your ViewController.swift create a IBOutlet of table view .**

_e.g. : @IBOutlet weak var yourTableView: BaseTableView!_

**4. now any touches on table view will handled the Keyboard as expected.**


**Ofcource you want to handle keyboard on scrolling tableview too .**
**just override this method on your ViewController where you have table view**


_func scrollViewDidScroll(_ scrollView: UIScrollView) {_

_self.view.endEditing(true)_

_}_


** Awesome .you are done.**