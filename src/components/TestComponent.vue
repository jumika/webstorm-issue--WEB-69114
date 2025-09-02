<template>
  <div>
    <!-- ctrl + space here on IBsInterface will import the interface and break computed part in defineComponent -->
    <!-- ofc this is unrealisti screnario, but who have the time to create a perfect reproduction for every issue.... -->
    {{((a: IBsInterface<unknown>) => a.haha)({haha: 'adasd'})}};
  </div>
</template>
<script lang="ts">
import { defineComponent } from "vue";

/**
 * ctrl + space or alt +enter here can't import IBsInterface
 */
// IBsInterface

defineComponent({
  props: {
    myText: { type: String }
  }
});
</script>
