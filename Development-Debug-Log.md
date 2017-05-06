#### May 6 2017 - connect QCombobox to signal not working

> Object::connect: No such slot framefab::FrameFabRvizPanel::getScaleFactor()

Please remember to declare public Q_SLOT**S**: instead of public Q_SLOT: for slot function. 
