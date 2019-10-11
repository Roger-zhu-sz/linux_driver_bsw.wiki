Test on SAMAD2 X PLAINED

I2C: sda1/scl1

INT:PD18

dts:
mchp_bsw@4a {
     compatible = "mchp_bsw";
     reg = <0x4a>;
     interrupt-parent = <&pioA>;
     interrupts = <114 0x0>;
     pinctrl-names = "default";
     pinctrl-0 = <&pinctrl_mxt_irq>;
}

pinctrl_mxt_irq: pinctrl_mxt_irq{
        pinmux = <PIN_PD18__GPIO>;
        bias-pull-up;
        input-debounce = <1>;
};