<template>
    <div class="mx-auto">
        <InvoiceThanksModal v-if="openThanks" @close="openThanks = false" />

        <div class="max-w-[800px] mb-4 mx-auto">
            <InvoiceNote />
        </div>

        <div class="mx-auto max-w-[500px] mb-7 text-center">
            Here is a preview of how your invoice will look like
        </div>

        <div ref="invoiceRef" id="invoice"
            class="invoice w-full max-w-[210mm] aspect-[1/1.414]  shadow-lg border p-[5%] min-[210mm]:p-[50px] mx-auto  invoice-font flex flex-col gap-5 justify-between">

            <!-- top -->
            <div class="">
                <!-- company info and logo -->
                <div class="flex justify-between ">
                    <!-- company info -->
                    <div class="w-[45%]">
                        <p class="font-semibold mb-2 invoice-font-large">
                            {{ formStore.form.sellerDetails.businessName }}
                        </p>
                        <p class="">
                            {{ formStore.form.sellerDetails.businessAddress.street }}
                        </p>
                        <p class="">
                            {{ formStore.form.sellerDetails.businessAddress.city }}, {{
                                formStore.form.sellerDetails.businessAddress.country }}.
                        </p>
                    </div>

                    <!-- logo -->
                    <div class="w-[30%] ">

                        <img v-if="formStore.form.sellerDetails.logo"
                            class="w-auto h-[50px] md:h-[100px] block ml-auto object-cover"
                            :src="formStore.form.sellerDetails.logo" alt="logo">

                    </div>
                </div>

                <!-- Invoice title -->
                <div class="flex justify-end my-3 min-[210mm]:my-5">
                    <p
                        class="uppercase font-bold  text-[clamp(16px,4vw,80px)] min-[210mm]:text-[35px] text-color-darkblue tracking-widest">
                        Invoice
                    </p>
                </div>

                <!-- customer info and invoice details -->
                <div class="justify-between gap-4 flex my-3 min-[210mm]:my-6">
                    <!-- customer info -->
                    <div class="w-[45%]">
                        <p class="  text-color-darkblue font-bold">
                            Bill To
                        </p>
                        <!-- client name -->
                        <p class="font-semibold my-1 min-[210mm]:my-2 invoice-font-large">
                            {{ formStore.form.clientDetails.clientName }}
                        </p>
                        <!-- business name -->
                        <p v-if="formStore.form.clientDetails.businessName" class="">
                            {{ formStore.form.clientDetails.businessName }}
                        </p>
                        <!-- email -->
                        <p v-if="formStore.form.clientDetails.email" class="">
                            {{ formStore.form.clientDetails.email }}
                        </p>
                        <!-- address street -->
                        <p class="">
                            {{ formStore.form.clientDetails.businessAddress.street }}
                        </p>
                        <!-- address country and city -->
                        <p class="">
                            {{ formStore.form.clientDetails.businessAddress.street }}, {{
                                formStore.form.clientDetails.businessAddress.street }}.
                        </p>
                    </div>

                    <!-- customer info -->
                    <div class="w-[45%]">
                        <table class="my-1 min-[210mm]:my-2 invoice-font w-fit  ml-auto">
                            <tbody>
                                <!-- invoice number -->
                                <tr class="">
                                    <td class="pb-1 min-[210mm]:pb-2 text-right"><span
                                            class="font-bold text-color-darkblue">Invoice
                                            #</span>
                                    </td>
                                    <td class="pb-1 min-[210mm]:pb-2  pl-4 min-[210mm]:pl-5 text-right"><span
                                            class="">{{
                                                formStore.form.invoiceDetails.invoiceNo }}</span></td>
                                </tr>
                                <!-- invoice date -->
                                <tr>
                                    <td class="pb-1 min-[210mm]:pb-2  text-right"><span
                                            class="font-bold text-color-darkblue">Invoice
                                            Date</span></td>
                                    <td class="pb-1 min-[210mm]:pb-2  text-right pl-4 min-[210mm]:pl-5"><span
                                            class="">{{
                                                dayjs(formStore.form.invoiceDetails.invoiceDate).format("DD MMM, YY")
                                            }}</span>
                                    </td>
                                </tr>
                                <!-- Due date -->
                                <tr>
                                    <td class="pb-1 min-[210mm]:pb-2  text-right"><span
                                            class="font-bold text-color-darkblue">Due
                                            Date</span></td>
                                    <td class="pb-1 min-[210mm]:pb-2  text-right pl-4 min-[210mm]:pl-5"><span
                                            class="">{{
                                                dayjs(formStore.form.invoiceDetails.dueDate).format("DD MMM, YY") }}</span>
                                    </td>
                                </tr>
                                <!-- tax number -->
                                <tr v-if="formStore.form.sellerDetails.taxId">
                                    <td class="pb-1 min-[210mm]:pb-2  text-right"><span
                                            class="font-bold text-color-darkblue">Tax
                                            Number</span></td>
                                    <td class="pb-1 min-[210mm]:pb-2  text-right pl-2 min-[210mm]:pl-5"><span
                                            class="">{{
                                                formStore.form.sellerDetails.taxId }}</span>
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>

                </div>
                <!-- Table Data -->
                <table class="w-full invoice-font-small">
                    <thead>
                        <tr class="font-bold backgroud-color-darkblue text-color-white border-b border-color-darkblue">
                            <th class="text-center p-1 min-[210mm]:p-2">QTY</th>
                            <th class="text-left p-1 min-[210mm]:p-2">Description</th>
                            <th class="text-right p-1 min-[210mm]:p-2 text-nowrap">Unit Price</th>
                            <th class="text-right p-1 min-[210mm]:p-2">Amount</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr v-for="item in formStore.form.itemDetails.items" :key="item.id" class="row-bg">
                            <td class="text-center p-1 min-[210mm]:p-2">{{ item.quantity }}</td>
                            <td class="text-left p-1 min-[210mm]:p-2 font-medium">{{ item.description }}</td>
                            <td class="text-right p-1 min-[210mm]:p-2">{{ item.unitPrice }}</td>
                            <td class="text-right p-1 min-[210mm]:p-2">
                                <span>{{ currency }}</span>{{ item.unitPrice! *
                                    item.quantity! }}
                            </td>
                        </tr>
                    </tbody>
                </table>

                <!-- totals -->
                <div class="flex justify-end border-t border-color-darkblue invoice-font-small">
                    <div class="w-[40%]">
                        <p class="flex justify-between p-0.5 min-[210mm]:p-1 border-b border-color-gray">
                            <span class="font-medium text-color-black">Subtotal</span>
                            <span class="text-color-black">{{ currency }}{{
                                formStore.form.itemDetails.totals.subTotal?.toFixed(2) }}</span>
                        </p>
                        <p v-if="formStore.form.itemDetails.totals.discount"
                            class="flex justify-between p-0.5 min-[210mm]:p-1 border-b border-color-gray">
                            <span class="font-medium text-color-black">Discount</span>
                            <span class="text-color-black">{{ currency }}{{
                                formStore.form.itemDetails.totals.discount.toFixed(2) }}</span>
                        </p>
                        <template v-if="formStore.form.itemDetails.totals.charges">
                            <p v-for="charge in formStore.form.itemDetails.charges" :key="charge.id"
                                class="flex justify-between p-0.5 min-[210mm]:p-1 border-b border-color-gray">
                                <template v-if="charge.chargeValue">
                                    <span class="font-medium text-color-black">{{ charge.name }} <span
                                            v-if="charge.type === 'rate'">({{
                                                charge.chargeValue
                                            }}%)</span></span>
                                    <span class="text-color-black">{{ currency }}
                                        <span class="text-color-black" v-if="charge.type === 'rate'">{{
                                            (charge.chargeValue! *
                                                formStore.form.itemDetails.totals.subTotal!) / 100 }}</span>
                                        <span class="text-color-black" v-if="charge.type === 'value'">{{
                                            charge.chargeValue.toFixed(2)
                                            }}</span>
                                    </span>
                                </template>
                            </p>
                        </template>
                        <p
                            class="backgroud-color-lightblue flex justify-between p-0.5 min-[210mm]:p-1 border-b border-color-darkblue text-color-darkblue">
                            <span class="font-bold">Total</span>
                            <span>{{ currency }}{{ formStore.form.itemDetails.totals.grandTotal?.toFixed(2) }}</span>
                        </p>
                    </div>
                </div>
            </div>

            <!-- buttom information -->
            <div v-if="formStore.form.invoiceDetails.paymentTerms || formStore.form.invoiceDetails.notes"
                class="flex justify-start pb-20">
                <div class="w-[40%]">
                    <p class="text-color-darkblue font-bold invoice-font mb-0.5 min-[210mm]:mb-1">Terms and Notes</p>
                    <div class="invoice-font-small">
                        <p v-if="formStore.form.invoiceDetails.paymentTerms" class="mb-0.5 min-[210mm]:mb-1">
                            {{ formStore.form.invoiceDetails.paymentTerms }}</p>
                        <p v-if="formStore.form.invoiceDetails.notes" class="">{{ formStore.form.invoiceDetails.notes }}
                        </p>
                    </div>
                </div>
            </div>
        </div>

        <div class="flex justify-center items-center my-5">
            <UButton size="xl" leading-icon="material-symbols:download-rounded" color="neutral" @click="printInvoice">
                Save
                Invoice
            </UButton>
        </div>

    </div>
</template>

<script setup lang="ts">
import dayjs from 'dayjs';

const formStore = useFormStore()
const currency = formStore.form.invoiceDetails.currency

// Reference to the invoice section
const invoiceRef = ref<HTMLElement | null>(null);
const openThanks = ref(false)

const printInvoice = () => {
    // installed and tried to use htmltocanvas and JSPDF but they didn't work due to oklch color type used by tailwind so I'm doing this manually
    const section = document.getElementById("invoice")
    if (!section) return

    const printWindow = window.open("", "", "width=800,height=600")
    if (!printWindow) return
    printWindow.document.open()
    printWindow.document.write(`
    <html>
      <head>
        <title>my_invoice</title>
        <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">

<style>
.invoice {
    background-color: white;
    color: black;
}

.text-color-darkblue {
    color: rgb(0, 0, 92)
}

.backgroud-color-darkblue {
    background-color: rgb(0, 0, 92)
}

.backgroud-color-lightblue {
    background-color: rgb(228, 231, 244)
}

.border-color-darkblue {
    color: rgb(0, 0, 92)
}

.border-color-gray {
    color: rgb(229, 230, 232);
}

.text-color-white {
    color: white
}

.backgroud-color-grey {
    background-color: rgb(238, 239, 239);
}

.backgroud-color-white {
    background-color: white;
}

.row-bg:nth-child(even) {
    background-color: white;
}

.row-bg:nth-child(odd) {
    background-color: rgb(229, 230, 232);
}

.text-color-black {
    color: black !important;
}
</style>
</head>

<body class="p-4">
        ${section.innerHTML}
      </body>

</html>
`)

    printWindow.document.close()

    // Give time to render before printing
    setTimeout(() => {
        printWindow.focus()
        printWindow.print()
        printWindow.close()
    }, 500) // 500ms usually enough
};

</script>

<style scoped>
.invoice {
    background-color: white;
    color: black;
}

.text-color-darkblue {
    color: rgb(0, 0, 92)
}

.backgroud-color-darkblue {
    background-color: rgb(0, 0, 92)
}

.backgroud-color-lightblue {
    background-color: rgb(228, 231, 244)
}

.border-color-darkblue {
    color: rgb(0, 0, 92)
}

.border-color-gray {
    color: rgb(229, 230, 232);
}

.text-color-white {
    color: white
}

.backgroud-color-grey {
    background-color: rgb(238, 239, 239);
}

.backgroud-color-white {
    background-color: white;
}

.row-bg:nth-child(even) {
    background-color: white;
}

.row-bg:nth-child(odd) {
    background-color: rgb(229, 230, 232);
}

.text-color-black {
    color: black !important;
}
</style>