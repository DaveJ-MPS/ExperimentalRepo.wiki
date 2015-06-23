Welcome to the ExperimentalRepo wiki!

![Test GitHub Wiki Image](https://raw.githubusercontent.com/DaveJ-MPS/ExperimentalRepo/master/Images/640px-NAMA_Machine_d%27Anticyth%C3%A8re_1.jpg)

This is a Creative Commons image of the Antikythera Mechanism from Wikimedia to test image linking and display in GitHub.


<hr>

![background](https://raw.githubusercontent.com/DaveJ-MPS/ExperimentalRepo/master/Images/gray_on_black_celtic_squares_seamless_background_pattern.jpg)

Once this bit is working I'll hopefully have functional code for backgrounds.<br>


#block-meh {
  background-image: url (https://raw.githubusercontent.com/DaveJ-MPS/ExperimentalRepo/master/Images/gray_on_black_celtic_squares_seamless_background_pattern.jpg)
}

background: no-repeat 0 0 / 50% 100%,
             no-repeat 100% 0 / 50% 100% transparent;
@include background-image(linear-gradient($foreground, $foreground 50%, $background 50%, $background), linear-gradient($background, $background 50%, $foreground 50%, $foreground));