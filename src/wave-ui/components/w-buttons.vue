<template lang="pug">
.w-buttons(
  :class="wrapperClasses"
  :style="wrapperStyle"
  role="group"
  @click="onGroupClick")
  template(v-if="items")
    w-button(
      v-for="(item, i) in buttonItems"
      :key="i"
      v-bind="btnProps(item)"
      @click="onItemClick(item, $event)")
      slot(:item="item" :index="i" :active="item._active") {{ item.label }}
  slot(v-else)
</template>

<script>
export default {
  name: 'w-buttons',
  inheritAttrs: false,

  props: {
    // Items-driven mode.
    items: { type: Array },
    // Active state: index (or id/value) when single, array when multiple.
    modelValue: { type: [Number, String, Array] },
    // Key used to resolve the v-model value from each item.
    // Auto-detected if omitted: 'id' > 'value' > index.
    itemValueKey: { type: String },
    multiple: { type: Boolean },
    mandatory: { type: Boolean }, // Keep at least one active at all times.
    disabled: { type: Boolean },
    // Gap between buttons. 0 (default) = stuck together.
    gap: { type: [Number, String], default: 0 },
    // Class applied to every button.
    buttonClass: { type: [String, Object, Array] },
    // Colors.
    color: { type: String },
    bgColor: { type: String },
    activeColor: { type: String },
    activeBgColor: { type: String },
    // Style variants — forwarded to buttons and also applied globally on the wrapper in stuck mode.
    dark: { type: Boolean },
    light: { type: Boolean },
    outline: { type: Boolean },
    text: { type: Boolean },
    round: { type: Boolean },
    shadow: { type: Boolean },
    tile: { type: Boolean },
    // Forwarded to every button.
    type: { type: String },
    noRipple: { type: Boolean, default: undefined },
    // Sizes (forwarded).
    xs: { type: Boolean },
    sm: { type: Boolean },
    md: { type: Boolean },
    lg: { type: Boolean },
    xl: { type: Boolean },
    width: { type: [Number, String] },
    height: { type: [Number, String] }
  },

  emits: ['update:modelValue', 'click'],

  // Slot mode: child w-button instances register here to receive the active state.
  provide () {
    return { wButtons: this }
  },

  created () {
    // Plain array on purpose: registering children must not retrigger a parent render
    // mid-mount (that corrupts the DOM patch and throws parentNode of null).
    this.childButtons = []
  },

  computed: {
    hasGap () {
      return !!~~this.gap
    },

    // Key used to build v-model values from items.
    resolvedValueKey () {
      if (this.itemValueKey) return this.itemValueKey
      if (this.items?.length && this.items.every(i => i.id !== undefined)) return 'id'
      if (this.items?.length && this.items.every(i => i.value !== undefined)) return 'value'
      return null // → 0-based index mode
    },

    // Build internal item list with _active flag and _val for v-model.
    buttonItems () {
      return (this.items || []).map((item, i) => {
        const val = this.resolvedValueKey ? item[this.resolvedValueKey] : i
        const active = this.modelValue !== undefined && this.modelValue !== null
          ? (this.multiple
            ? (Array.isArray(this.modelValue) && this.modelValue.includes(val))
            : this.modelValue === val)
          : !!item.active
        return { ...item, _index: i, _val: val, _active: active }
      })
    },

    wrapperClasses () {
      return [
        'w-buttons',
        this.hasGap && 'w-buttons--gap',
        this.round && 'w-buttons--round',
        this.shadow && !this.hasGap && 'w-buttons--shadow',
        this.tile && 'w-buttons--tile'
      ]
    },

    wrapperStyle () {
      if (!this.hasGap) return null
      return { gap: `calc(var(--w-base-increment) * ${~~this.gap})` }
    },

    // Shared size/style props forwarded to every button.
    sharedProps () {
      return {
        type: this.type,
        dark: this.dark || null,
        light: this.light || null,
        tile: this.tile || null,
        noRipple: this.noRipple,
        xs: this.xs || null,
        sm: this.sm || null,
        md: this.md || null,
        lg: this.lg || null,
        xl: this.xl || null,
        width: this.width,
        height: this.height
      }
    }
  },

  methods: {
    isActive (val) {
      if (this.modelValue === undefined || this.modelValue === null) return false
      return this.multiple
        ? (Array.isArray(this.modelValue) && this.modelValue.includes(val))
        : this.modelValue === val
    },

    btnProps (item) {
      const active = item._active
      return {
        ...this.sharedProps,
        color:    active ? (this.activeColor || item.color || this.color) : (item.color || this.color || null),
        bgColor:  active ? (this.activeBgColor || item.bgColor || null) : null,
        outline:  !active && this.outline || null,
        text:     !active && !this.outline || null,
        shadow:   this.hasGap && this.shadow || null,
        round:    this.hasGap && this.round || null,
        icon: this.$slots.default ? null : (item.icon || null),
        iconProps: item.iconProps,
        disabled: this.disabled || item.disabled || null,
        active,
        'aria-pressed': active ? 'true' : 'false',
        class: [this.buttonClass, item.class, { 'w-buttons__btn--active': active }]
      }
    },

    onItemClick (item, e) {
      if (this.disabled || item.disabled) return
      this.toggle(item._val, item._index)
      this.$emit('click', item, item._index, e)
    },

    // Slot mode only. Items mode handles clicks on each button.
    onGroupClick (e) {
      if (this.items || this.disabled) return
      const btn = this.childButtons.find(c => c.$el === e.target || c.$el?.contains?.(e.target))
      if (!btn || btn.disabled || btn.loading) return
      const i = this.childButtons.indexOf(btn)
      this.toggle(i, i)
      this.$emit('click', null, i, e)
    },

    register (btn) {
      if (!this.childButtons.includes(btn)) this.childButtons.push(btn)
      btn.$forceUpdate?.()
    },

    unregister (btn) {
      const i = this.childButtons.indexOf(btn)
      if (i >= 0) this.childButtons.splice(i, 1)
    },

    isSlotActive (btn) {
      return this.isActive(this.childButtons.indexOf(btn))
    },

    toggle (val, index) {
      let next
      if (this.multiple) {
        const current = Array.isArray(this.modelValue) ? [...this.modelValue] : []
        const idx = current.indexOf(val)
        if (idx === -1) {
          next = [...current, val]
        }
        else {
          if (this.mandatory && current.length === 1) return // keep at least one
          next = current.filter(v => v !== val)
        }
      }
      else {
        if (this.modelValue === val) {
          if (this.mandatory) return // keep at least one
          next = null
        }
        else {
          next = val
        }
      }
      this.$emit('update:modelValue', next)
    }
  }
}
</script>

<style lang="scss">
.w-buttons {
  display: inline-flex;
  vertical-align: middle;

  // --- Stuck mode (default, gap = 0) ---
  &:not(.w-buttons--gap) {
    .w-button {
      border-radius: 0;
      box-shadow: none;
    }
    .w-button:not(:first-child) {margin-left: -1px;}
    .w-button:hover, .w-button:focus-visible,
    .w-buttons__btn--active {z-index: 1;}

    .w-button:first-child {border-radius: var(--w-border-radius) 0 0 var(--w-border-radius);}
    .w-button:last-child {border-radius: 0 var(--w-border-radius) var(--w-border-radius) 0;}

    // Single button in the group gets full radius.
    .w-button:only-child {border-radius: var(--w-border-radius);}

    // Inner 2px only on the active button, so inactive segments stay square where they meet.
    .w-buttons__btn--active {border-radius: 2px;}
    .w-buttons__btn--active:first-child {border-radius: var(--w-border-radius) 2px 2px var(--w-border-radius);}
    .w-buttons__btn--active:last-child {border-radius: 2px var(--w-border-radius) var(--w-border-radius) 2px;}
    .w-buttons__btn--active:only-child {border-radius: var(--w-border-radius);}

    &.w-buttons--round {
      .w-button:first-child {
        border-radius: 99em 0 0 99em;
        padding-left: calc(var(--w-base-increment) * 3);
      }
      .w-button:last-child {
        border-radius: 0 99em 99em 0;
        padding-right: calc(var(--w-base-increment) * 3);
      }
      .w-button:only-child {
        border-radius: 99em;
        padding-left: calc(var(--w-base-increment) * 3);
        padding-right: calc(var(--w-base-increment) * 3);
      }
      .w-buttons__btn--active:first-child {border-radius: 99em 2px 2px 99em;}
      .w-buttons__btn--active:last-child {border-radius: 2px 99em 99em 2px;}
      .w-buttons__btn--active:only-child {border-radius: 99em;}
    }
    &.w-buttons--tile .w-button {border-radius: 0;}
    &.w-buttons--shadow {box-shadow: var(--w-box-shadow);}
  }

  // --- Gap mode ---
  // Gap is applied via inline style.
  // round / shadow / tile are forwarded per-button via btnProps().
}
</style>
