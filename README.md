
# Nice!View Gopher

A nice!view ZMK mod for displaying an animated Gopher on the shield.

This was done during my time at [GoLab 2025](https://golab.io) when I was learning how to type on my Corne and I thought that a Gopher animation would be fantastic to make in the spirit of the conference.




![Logo](assets/gopher.gif)


## Usage/Examples

In your `west.yaml` file you will need to input the following:

Add the remote:
```yaml
- name: richkarus
  url-base: https://github.com/richkarus
```

Then add the project reference:
```yaml
- name: nice-view-gopher
  remote: richkarus
  revision: main
```


## Contributing

Contributions are always welcome!

Please open a pull request.


## Acknowledgements

The work done in this repository couldn't have been done without the following acknowledgments. I would recommend to anyone wanting to do their own animation to go and visit GPEye's tutorial below where they go into depth on how to construct the animation in preparation for loading it onto the nice!view.

- [GPEye's Urchin Animation Template](https://github.com/GPeye/urchin-peripheral-animation)
- [Gopher animation](https://github.com/egonelbre/gophers)
- [lvgl](https://github.com/lvgl/lvgl)
- [Nice keyboards](https://nicekeyboards.com)

