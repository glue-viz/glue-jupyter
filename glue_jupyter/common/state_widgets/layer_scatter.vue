<template>
    <div class="glue-layer-scatter">
        <div class="text-subtitle-2 font-weight-bold">Color</div>
        <div>
            <v-select label="color" :items="cmap_mode_items" v-model="cmap_mode_selected" hide-details />
        </div>
        <template v-if="(cmap_mode_items[cmap_mode_selected] || {}).title === 'Linear'">
            <div>
                <v-select label="attribute" :items="cmap_att_items" v-model="cmap_att_selected" hide-details />
            </div>
            <div>
                <glue-float-field label="min" v-model:value="cmap_vmin" echo-type="float" />
            </div>
            <div>
                <glue-float-field label="max" v-model:value="cmap_vmax" echo-type="float" />
            </div>
            <div>
                <v-select label="colormap" :items="cmap_items" v-model="cmap" hide-details/>
            </div>
        </template>
        <div>
            <div class="slider-label">opacity</div>
            <glue-throttled-slider wait="300" min="0" max="1" step="0.01" v-model:value="alpha" echo-type="float" hide-details />
        </div>
        <div class="text-subtitle-2 font-weight-bold">Points</div>
        <div>
            <div class="slider-label">show points</div>
            <v-switch v-model="markers_visible" hide-details style="margin-top: 0" />
        </div>
        <template v-if="markers_visible">
            <div>
                <v-select label="type" :items="points_mode_items" v-model="points_mode_selected" hide-details />
            </div>
            <div v-if="density_map === false">
                <v-select label="size" :items="size_mode_items" v-model="size_mode_selected" hide-details />
            </div>
            <template v-if="(size_mode_items[size_mode_selected] || {}).title === 'Linear'">
                <div>
                    <v-select label="attribute" :items="size_att_items" v-model="size_att_selected" hide-details />
                </div>
                <div>
                    <glue-float-field label="min" v-model:value="size_vmin" echo-type="float" />
                </div>
                <div>
                    <glue-float-field label="max" v-model:value="size_vmax" echo-type="float" />
                </div>
            </template>
            <template v-if="density_map">
                <div>
                    <div class="slider-label">dpi</div>
                    <glue-throttled-slider wait="300" min="12" max="144" step="1" v-model:value="dpi" echo-type="float" hide-details />
                </div>
                <div>
                    <div class="slider-label">contrast</div>
                    <glue-throttled-slider wait="300" min="0" max="1" step="0.01" v-model:value="density_contrast" echo-type="float"
                                         hide-details />
                </div>
            </template>
            <template v-else>
                <template v-if="(size_mode_items[size_mode_selected] || {}).title === 'Fixed'">
                    <div>
                        <glue-float-field label="size" v-model:value="size" echo-type="int" />
                    </div>
                </template>
                <div>
                    <div class="slider-label">fill markers</div>
                    <v-switch v-model="fill" hide-details style="margin-top: 0" />
                </div>
                <div>
                    <div class="slider-label">size scaling</div>
                    <glue-throttled-slider wait="300" min="0.1" max="10" step="0.01" v-model:value="size_scaling" echo-type="float"
                        hide-details />
                </div>
            </template>
        </template>
        <div class="text-subtitle-2 font-weight-bold" :style="markers_visible ? {} : {marginTop: '6px'}">Line</div>
        <div>
            <div class="slider-label">show line</div>
            <v-switch v-model="line_visible" hide-details style="margin-top: 0"/>
        </div>
        <template v-if="line_visible">
            <div>
                <div class="slider-label">width</div>
                <glue-throttled-slider wait="300" min="1" max="20" step="1" v-model:value="linewidth" echo-type="float" hide-details />
            </div>
            <div>
                <v-select label="linestyle" :items="linestyle_items" v-model="linestyle_selected" hide-details />
            </div>
        </template>
        <template v-if="!density_map">
            <div class="text-subtitle-2 font-weight-bold">Error bars</div>
            <v-switch label="x error bars" v-model="xerr_visible" hide-details />
            <v-select v-if="xerr_visible" label="x uncertainty" :items="xerr_att_items" v-model="xerr_att_selected" hide-details />
            <v-switch label="y error bars" v-model="yerr_visible" hide-details />
            <v-select v-if="yerr_visible" label="y uncertainty" :items="yerr_att_items" v-model="yerr_att_selected" hide-details />
        </template>
        <div class="text-subtitle-2 font-weight-bold" :style="markers_visible ? {} : {marginTop: '6px'}">Vectors</div>
        <div>
            <div class="slider-label">show vectors</div>
            <v-switch v-model="vector_visible" hide-details style="margin-top: 0"/>
        </div>
        <template v-if="vector_visible">
            <div>
                <v-select label="vx" :items="vx_att_items" v-model="vx_att_selected" hide-details />
            </div>
            <div>
                <v-select label="vy" :items="vy_att_items" v-model="vy_att_selected" hide-details />
            </div>
            <div>
                <v-select label="vector origin" :items="vector_origin_items" v-model="vector_origin_selected" hide-details/>
            </div>
            <div>
                <div class="slider-label">vector size</div>
                <glue-throttled-slider wait="300" min="0.01" max="1" step="0.01" v-model:value="vector_scaling" echo-type="float"
                    hide-details />
            </div>
        </template>
    </div>
</template>
<script>
</script>
<style id="layer_scatter">
.glue-layer-scatter .slider-label {
    font-size: 12px;
    height: 16px;
    margin-top: 6px;
}
</style>
