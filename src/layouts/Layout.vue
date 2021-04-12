<template>
  <v-app id="inspire">
    <Header
      v-model="expandOnHover"
      @searchPatient="searchPatientDialog = true"
    ></Header>
    <Sidebar :expand-on-hover.sync="expandOnHover"></Sidebar>
    <v-content>
      <v-container class="fill-height" fluid>
        <router-view
          :searchPatientDialog="searchPatientDialog"
          :setSearchPatientDialog="(val) => (searchPatientDialog = val)"
        />
      </v-container>
    </v-content>

    <Footer></Footer>
  </v-app>
</template>

<script>
import Header from "./header/Header";
import Sidebar from "./sidebar/Sidebar";
import Footer from "./footer/Footer";
import { mapState, mapMutations } from "vuex";
export default {
  name: "Layout",

  components: {
    Header,
    Sidebar,
    Footer,
  },

  props: {
    source: String,
  },
  data: () => ({
    expandOnHover: false,
    searchPatientDialog: false,
  }),
  computed: {
    ...mapState(["Customizer_drawer"]),
  },

  methods: {
    ...mapMutations({
      setCustomizerDrawer: "SET_CUSTOMIZER_DRAWER",
    }),
  },
};
</script>
